# Architecture

## Memory Layout

Total heap at boot: ~103KB contiguous. ~92KB is consumed by fixed buffers before the ROM even loads.

| Buffer | Size | Purpose |
|---|---|---|
| `fbuf` | 46KB | Framebuffer — 160x144 pixels @ RGB565 |
| `bank0Cache` | 16KB | ROM bank 0, always resident in RAM |
| `bank1Cache` | 16KB | LRU cache for banks 1+ (streamed from SD on miss) |
| `cram` | 8KB | Cartridge RAM (save data) |
| `gbp` | 5KB | peanut-gb emulator state struct |
| `lbuf` | 1KB | Line buffer for 2x scaling |
| **Total** | **~92KB** | ~11KB remaining for runtime use |

> There is no PSRAM on this board. Every byte lives in internal SRAM.

---

## Boot Initialization Order

**This order is sacred. Do not change it.**

```cpp
void setup() {
  // 1. Malloc ALL large buffers FIRST (heap is pristine here)
  fbuf       = (uint16_t*)malloc(GB_W * GB_H * 2);   // 46KB
  bank0Cache = (uint8_t*)malloc(ROMBANK);              // 16KB
  bank1Cache = (uint8_t*)malloc(ROMBANK);              // 16KB
  cram       = (uint8_t*)malloc(CRAM);                 //  8KB
  gbp        = (struct gb_s*)malloc(sizeof(struct gb_s)); // 5KB
  lbuf       = (uint16_t*)malloc(GB_W * 2 * 2);       //  1KB

  // 2. SD.begin() SECOND (needs contiguous blocks for FAT buffers)
  SD.begin(SD_CS, sdspi, 400000);    // 400kHz required by SD spec
  SD.end();
  SD.begin(SD_CS, sdspi, 25000000);  // Renegotiate to 25MHz

  // 3. TFT init THIRD (can work with fragmented heap)
  tft.init();

  // 4. Bluepad32 LAST (gets whatever is left)
  BP32.setup(&onConn, &onDisc);
}
```

### Why This Order Matters

Bluepad32's BT stack allocates ~47KB **before `setup()` runs** (inside Arduino's `main()`). After a software reset, only ~56KB of contiguous heap remains instead of ~103KB. By allocating all large buffers first — before `SD.begin()` fragments the heap further — every `malloc()` call succeeds against a clean heap.

If `SD.begin()` runs before the mallocs, it fragments the heap and the 46KB framebuffer allocation fails silently, returning `NULL` and causing a white screen.

---

## ROM Bank Cache

### 2-Bank LRU Strategy

Bank 0 is always resident. Banks 1+ are loaded on demand into a single 16KB cache slot.

```cpp
IRAM_ATTR uint8_t gb_rom_read(struct gb_s *gb, const uint_fast32_t a) {
  uint8_t result;
  uint32_t base;

  if (a < ROMBANK) return bank0Cache[a];  // Bank 0: always cached

  base = (a / ROMBANK) * ROMBANK;

  if (base == bank1Base) {
    bank1LRU = ++lruCounter;
    result = bank1Cache[a - base];
    return result;
  }

  // Cache miss — load entire 16KB bank in one SD transaction
  bank1Base = base;
  bank1LRU  = ++lruCounter;
  romf.seek(base);
  romf.read(bank1Cache, min((uint32_t)ROMBANK, romsz - base));
  return bank1Cache[a - base];
}
```

A single `romf.read(16384)` is one SD transaction (~5ms). Reading 16,384 individual bytes is 16,384 transactions (~450ms). The Game Boy's sequential code execution gives strong spatial locality, so a full bank read almost always covers the next N frames entirely.

### Full ROM Cache (Small ROMs)

On ROM load, the emulator checks if the entire ROM fits in remaining heap:

```cpp
uint32_t freeNow = ESP.getMaxAllocHeap();
if (romsz <= freeNow - 16384) {
  romCache = (uint8_t*)malloc(romsz);
  romf.read(romCache, romsz);
  romCached = true;
}
```

| ROM | Size | Result |
|---|---|---|
| Tetris | 32KB | Fits in RAM → 0ms SD reads → 60 FPS |
| Super Mario Land | 64KB | Fits in RAM → 60 FPS |
| Kirby | 128KB | Falls back to 2-bank cache → 15–25 FPS |
| 256KB+ | 256KB+ | 2-bank cache → 12–18 FPS |

---

## Framebuffer Architecture

The emulator renders all 144 scanlines into `fbuf` in RAM, then pushes the entire 46KB in a single SPI transaction.

```cpp
// During emulation — pure RAM write, zero SPI calls:
IRAM_ATTR void lcd_draw_line(struct gb_s *gb, const uint8_t *px, const uint_fast8_t line) {
  uint16_t *dst = fbuf + line * GB_W;
  int x;
  for (x = 0; x < GB_W; x++) dst[x] = DMG[px[x] & 3];
}

// After frame is complete — one 46KB SPI burst:
void pushFrame() {
  tft.startWrite();
  tft.setAddrWindow(gbX, gbY, GB_W, GB_H);
  tft.pushColors(fbuf, GB_W * GB_H, true);
  tft.endWrite();
}
```

The CPU runs `gb_run_frame()` at full 240MHz with zero SPI stalls. The single burst transfer takes ~4ms. Without the framebuffer, 144 separate scanline transfers stalled the CPU 144 times per frame, yielding 8–9 FPS.

---

## Bus Isolation

| Bus | Device | Speed | Reason |
|---|---|---|---|
| HSPI | ST7796 Display | 80MHz | Display-only; high throughput for framebuffer |
| VSPI | MicroSD | 25MHz | SD-only; isolated to avoid timing conflicts |

Sharing a high-speed SPI bus between display and SD requires complex CS arbitration that is not feasible here. Any attempt to share caused display corruption.

---

## Compiler Optimizations

```cpp
#pragma GCC optimize("O3,unroll-loops,inline-functions,fast-math")
#pragma GCC target("xtensa")
```

`IRAM_ATTR` is applied to `gb_rom_read` and `lcd_draw_line` — the two hottest functions in the emulation loop. This places them in fast internal RAM, eliminating flash cache misses on every call.

---

*Next: [[Optimization Log]]*