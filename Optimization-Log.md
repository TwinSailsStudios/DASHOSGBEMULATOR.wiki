# Optimization Log

A complete record of every optimization attempted during development — successful and failed. Over 60 hours of engineering history.

---

## Successful Optimizations

### 1. SD Card Initialization Order (CRITICAL)

**Problem:** White screen crashes and SD init failures after software reset.

**Root Cause:** Bluepad32's BT stack allocates ~47KB before `setup()` runs, fragmenting the heap. `SD.begin()` needs contiguous blocks for its FAT buffers and can't find them after the heap is fragmented.

**Solution:** Allocate all large buffers before calling `SD.begin()`. See [[Architecture]] for the full boot order.

**Impact:** Eliminated all white screen crashes. This was the first critical bug.

---

### 2. SD Speed Negotiation

**Problem:** SD running at 400kHz = ~50KB/s. A 16KB bank read took 330ms, yielding under 2 FPS.

**Solution:** Initialize at the SD-spec-required 400kHz, then immediately renegotiate:

```cpp
SD.begin(SD_CS, sdspi, 400000);    // SD spec requires 400kHz for handshake
SD.end();
SD.begin(SD_CS, sdspi, 25000000);  // Renegotiate to 25MHz
```

| Speed | 16KB Read | Notes |
|---|---|---|
| 400kHz | ~330ms | SD spec init speed — unusable for gameplay |
| 25MHz | ~5ms | Stable sweet spot |
| 50MHz | N/A | Card detection failures on some cards |

**Impact:** 3 bank switches went from ~1 second of overhead to ~15ms per frame.

---

### 3. 2-Bank LRU Cache with Block Reads

**Problem:** Byte-by-byte SD reads = ~450ms per frame (2 FPS).

**Root Cause:** Each individual byte read is a separate SD transaction. 16,384 bytes = 16,384 transactions.

**Solution:** Load an entire 16KB bank in a single `romf.read()` call on cache miss. Bank 0 always stays in RAM.

**Impact:** 12.8x speedup — 450ms per frame down to 35–67ms.

**Why it works:** The Game Boy CPU has strong sequential code locality. Once a bank is loaded, it's likely to be accessed thousands of times before the next bank switch.

---

### 4. Full Framebuffer Architecture

**Problem:** Per-scanline SPI calls = 8–9 FPS (144 separate transactions per frame).

**Failed first attempt:**
```cpp
// SLOW — 144 SPI calls per frame:
void lcd_draw_line(..., uint8_t line) {
  tft.setAddrWindow(GB_X, GB_Y + line, GB_W, 1);
  tft.startWrite();
  tft.pushColors(lbuf, 160, true);
  tft.endWrite();
}
```

**Working solution:** Render all scanlines into a 46KB framebuffer, then push in one burst.

**Impact:** 8–9 FPS → 60 FPS. Single most impactful optimization after the SD init fix.

**Common mistake to avoid:** After adding the framebuffer, accidentally looping `pushColors` per line still makes 144 calls and defeats the entire purpose:

```cpp
// WRONG — still 144 SPI calls:
for (int y = 0; y < GB_H; y++)
  tft.pushColors(fbuf + y * GB_W, GB_W, true);

// CORRECT — one call:
tft.pushColors(fbuf, GB_W * GB_H, true);
```

---

### 5. IRAM_ATTR on Hot Path Functions

```cpp
IRAM_ATTR uint8_t gb_rom_read(struct gb_s *gb, const uint_fast32_t a);
IRAM_ATTR void lcd_draw_line(struct gb_s *gb, const uint8_t *px, const uint_fast8_t line);
```

These two functions are called thousands of times per frame. `IRAM_ATTR` places them in internal RAM instead of flash, eliminating cache misses on every invocation.

---

### 6. Compiler Optimizations

```cpp
#pragma GCC optimize("O3,unroll-loops,inline-functions,fast-math")
#pragma GCC target("xtensa")
```

Loop unrolling reduces branch overhead. Function inlining eliminates call overhead. `fast-math` enables approximations that are safe for an emulator context.

---

### 7. Full ROM Cache for Small ROMs

On ROM load, if the entire ROM fits in remaining heap, it's cached entirely in RAM. Tetris (32KB) and Super Mario Land (64KB) both fit, achieving zero SD reads during gameplay and a locked 60 FPS.

---

## Failed Optimizations

These were all attempted and reverted. Documented here to save future time.

---

### F1. Third Bank Cache

**Attempt:** Add a third 16KB bank cache slot.

**Result:** CATASTROPHIC FAILURE. Total allocation (92KB + 16KB) exceeded the 103KB heap. `malloc()` succeeded due to heap fragmentation patterns, but `SD.begin()` then couldn't find contiguous FAT buffers. The system entered an unstable state with GPIO glitches on the backlight pin.

**Lesson:** The memory budget is a hard limit. Stay within ~90% of available heap. Never assume `malloc()` succeeding means the system is healthy.

---

### F2. Removing Framebuffer to Save Memory

**Attempt:** Eliminate the 46KB `fbuf` and render directly to the display.

**Result:** Severe rendering artifacts and visible screen tearing. Display updates became visible mid-frame with no double-buffering.

**Lesson:** The framebuffer is both a performance optimization *and* a correctness requirement.

---

### F3. malloc After SD.begin()

**Attempt:** Initialize SD first, then allocate buffers.

**Result:** White screen, SD init failures. SD.begin() fragmented the heap such that `malloc(46KB)` returned NULL.

---

### F4. 4-Slot LRU Bank Cache

**Attempt:** 4 × 16KB = 64KB of bank cache.

**Result:** Screen flashing black and white rapidly.

**Root cause:** 64KB + 92KB = 156KB total, exceeding the 103KB heap. All `malloc()` calls failed silently and returned NULL. The error-state code toggled the backlight as a signal, creating the flashing effect.

**Lesson:** Silent NULL returns from `malloc()` create extremely confusing hardware symptoms. Always check `malloc()` return values.

---

### F5. SD at 50MHz from the Start

**Attempt:** Skip 400kHz init, go straight to 50MHz.

**Result:** Card detection failed — no filesystem mount.

**Lesson:** The SD specification requires 400kHz initialization for the card handshake. This is not optional.

---

### F6. Shared HSPI Bus (Display + SD)

**Attempt:** Run display and SD card on the same SPI bus.

**Result:** Display corruption and timing conflicts.

**Lesson:** High-speed SPI devices cannot share a bus without proper CS arbitration. Use separate hardware SPI peripherals.

---

### F7. Software SPI for SD

**Attempt:** Bit-banged SPI to free up hardware SPI.

**Result:** 2 FPS — completely unusable.

**Lesson:** Bit-banging SPI is 50–100x slower than hardware SPI. Never use it for storage.

---

### F8. GBC Color Implementation

**Attempt:** GBC palette array declared and referenced in `lcd_draw_line`.

**Result:** Screen alternating between black frames and valid DMG frames.

**Root cause:** `gbcPal` was declared but never populated — all values were `0x0000` (black). More fundamentally, peanut-gb does **not** expose GBC palette data through the `lcd_draw_line` `px[]` array. The `px[]` values are always 0–3 regardless of DMG/GBC mode. True GBC color requires a separate palette callback that does not exist in standard peanut-gb.

**Lesson:** peanut-gb is a DMG-only core in its standard configuration. GBC support requires library modification or a different emulation core entirely.

---

### F9. esp_restart() as Heap Guard

**Attempt:** Call `esp_restart()` when heap gets low, hoping a fresh boot recovers memory.

**Result:** Completely useless. Heap is still fragmented after restart.

**Lesson:** `esp_restart()` is a software CPU reset. Bluepad32 re-initializes the BT stack before `setup()` runs again, fragmenting the heap immediately — same as every other boot.

---

### F10. Deep Sleep Heap Recovery

**Attempt:** Enter deep sleep, hoping the BT stack doesn't restart on wake.

**Result:** Failed. Heap still fragmented after wake.

**Lesson:** Bluepad32 restarts the BT stack on deep sleep wakeup, same as on cold boot. There is no software path to a clean heap on this platform.

---

*Next: [[Performance]]*