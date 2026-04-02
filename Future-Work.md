# Future Work

Open engineering questions and planned improvements. These represent the next optimization sprint.

---

## 1. DMA Double-Buffering

**Goal:** Overlap CPU emulation with SPI display transfer using DMA, eliminating the ~4ms stall per frame.

**Current (Sequential):**
```
gb_run_frame()   // ~12ms
pushFrame()      // ~4ms — CPU stalls here
Total: ~16ms = 62.5 FPS ceiling
```

**Desired (Parallel):**
```
Frame N:   gb_run_frame() → fbuf[0]
           startDMA(fbuf[0])       // Non-blocking

Frame N+1: gb_run_frame() → fbuf[1]  // While fbuf[0] transfers
           waitDMA()                 // Wait only if needed
           startDMA(fbuf[1])
```

**Open Questions:**
1. How to configure TFT_eSPI DMA on HSPI specifically?
2. Does double-buffering require 2×46KB = 92KB? That likely exceeds remaining heap.
3. What is the DMA completion callback mechanism in TFT_eSPI?
4. Does DMA interact with the `USE_HSPI_PORT` byte-swap quirk?

**Target API:**
```cpp
void setupDMA();
void startDMA_pushFrame(uint16_t *buffer);
bool isDMAComplete();
void waitDMA();
```

**Constraint:** Double-buffering at 2×46KB = 92KB total likely won't fit in the ~11KB of remaining heap. A single-buffer DMA with careful timing may be the only feasible path.

---

## 2. ROM Prefetch Buffer

**Goal:** Hide SD latency for large ROMs by prefetching the next bank while the CPU emulates the current one.

**Strategy:** When bank N is loaded, immediately begin loading bank N+1 into a prefetch buffer. Game Boy code has sequential locality — the next bank is usually needed within a few frames.

**Proposed Implementation:**
```cpp
uint8_t  prefetchBuf[8192];        // 8KB — fits in ~11KB remaining heap
uint32_t prefetchBase = 0xFFFFFFFF;
bool     prefetchValid = false;

void triggerPrefetch(uint32_t nextBank);
uint8_t gb_rom_read_with_prefetch(struct gb_s *gb, const uint_fast32_t a);
```

**Open Questions:**
1. Can 8KB safely fit in the remaining ~11KB heap without causing downstream allocation failures?
2. Should prefetch be interrupt-driven or polled between frames?
3. How to avoid cache thrashing when the prefetch prediction is wrong (e.g., game does a far jump)?

---

## 3. GBC Color Implementation

**Goal:** Proper Game Boy Color palette rendering.

**The Problem:** peanut-gb's `lcd_draw_line` callback always passes `px[]` values of 0–3, regardless of DMG/GBC mode. The GBC hardware palette data is never surfaced through this interface. A GBC palette array that reads these values will always produce DMG-style rendering.

**Open Questions:**
1. Does peanut-gb expose GBC palette data through any other callback or struct field?
2. What compile flags (if any) enable GBC color in peanut-gb?
3. Is a minimal fork of peanut-gb the only path to correct GBC color?
4. Memory overhead estimate for full GBC palette storage (4 palettes × 3 types × 4 colors × 2 bytes = 96 bytes — trivial)?

**Constraint:** Must not break existing DMG palette system. Library source modification is acceptable as a last resort.

---

## 4. Matrix Mode Easter Egg

**Goal:** "Matrix falling characters" animation on the 480×320 display.

**Requirements:**
- ~15 FPS (acceptable for an easter egg)
- Under 2KB heap allocation
- No fragmentation — use fixed-size stack arrays only
- Must work with the existing TFT object
- Simple math only (no trig tables needed at this resolution)

**Target API:**
```cpp
void matrixModeInit();
void matrixModeUpdate();   // Called at 15 FPS
void matrixModeCleanup();
```

---

## 5. Advanced Optimizations (Lower Priority)

These are feasibility questions — implement only if the constraints allow:

| Optimization | Question |
|---|---|
| **SPI transaction batching** | Can multiple `pushColors` calls be merged into a single CS assertion? |
| **Partial framebuffer updates** | Only redraw changed scanlines (dirty region tracking). Worth the complexity? |
| **Async SD reads via FreeRTOS** | Read next bank on a background task while the main core emulates. Feasible with Bluepad32 BT stack also running? |
| **Custom peanut-gb fork** | Minimal changes to reduce per-frame callback overhead. |
| **Xtensa assembly** | Hand-optimized assembly for the pixel rendering loop in `lcd_draw_line`. |

---

## Code Style Requirements for Any Fork

If extending or forking this project:

1. Declare all variables at the top of their function (C89-style — required for this GCC version)
2. No non-ASCII characters in comments (causes compile errors on this toolchain)
3. Use existing buffer names: `fbuf`, `bank0Cache`, `bank1Cache`, `cram`, `gbp`, `lbuf`
4. Always check `malloc()` return values and enforce heap limits before allocating

---

*See also: [[Optimization Log]] for everything that has already been tried*