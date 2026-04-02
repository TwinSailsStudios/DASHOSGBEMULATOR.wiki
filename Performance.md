# Performance

## Current Benchmarks

| Scenario | Scale | Frame Skip | FPS | Playability |
|---|---|---|---|---|
| 32KB ROM (Tetris), fully cached | 1x | 0 | 60 | Perfect |
| 32KB ROM (Tetris), fully cached | 2x | 0 | 30 | Perfect |
| 64KB ROM (Super Mario Land), fully cached | 1x | 0 | 60 | Perfect |
| 64KB ROM (Super Mario Land), fully cached | 2x | 0 | 30 | Perfect |
| 128KB ROM (Kirby), 2-bank cache | 1x | 0 | 15–20 | Playable |
| 128KB ROM (Kirby), 2-bank cache | 2x | 0 | 8–12 | Marginal |
| 256KB+ ROM, 2-bank cache | 1x | 0 | 12–18 | Choppy |
| 256KB+ ROM, 2-bank cache | 2x | 0 | 6–10 | Unplayable |
| Performance mode (any ROM) | 1x | 8 | 60+ | Good |
| Any ROM at 400kHz SD (old bug) | 1x | 0 | 1–2 | Broken |
| Per-scanline rendering (old bug) | 1x | 0 | 8–9 | Broken |

---

## Frame Timing Breakdown

Current sequential frame execution:

| Phase | Time |
|---|---|
| `gb_run_frame()` — CPU emulation | ~12ms |
| `pushFrame()` — SPI transfer of 46KB | ~4ms |
| **Total** | **~16ms (~62.5 FPS max)** |

The CPU stalls during the SPI transfer. DMA-based double-buffering (see [[Future Work]]) could overlap these two phases, potentially reducing effective frame time.

---

## Theoretical Performance Ceiling

Given:
- 240MHz ESP32 CPU
- 80MHz HSPI to display
- 160×144 framebuffer = 23,040 pixels = 46,080 bytes
- peanut-gb emulation overhead

### SPI Throughput

At 80MHz SPI with 8-bit transfers: 10MB/s effective throughput.

```
46,080 bytes / 10,000,000 bytes/sec = 4.6ms per frame transfer
```

That gives a hard ceiling of ~217 FPS from SPI alone if CPU emulation were instant.

### CPU Emulation Overhead

The Game Boy runs at 4.194MHz. The ESP32 at 240MHz has roughly 57 cycles per Game Boy cycle for emulation overhead. peanut-gb's interpreter is efficient but not cycle-exact, so real overhead is higher.

Current measurement: ~12ms per frame = ~83 FPS ceiling from CPU alone.

### Combined Ceiling (Without DMA)

Sequential CPU + SPI: ~16ms = **62.5 FPS theoretical max** (achieved in practice on cached ROMs).

### Combined Ceiling (With DMA Double-Buffering)

Overlapping CPU emulation with SPI transfer: bottleneck becomes whichever is slower.
- CPU: ~12ms
- SPI: ~4ms
- Overlap saves ~4ms per frame → effective frame time ~12ms = **~83 FPS theoretical max**

### SPI Overclocking

80MHz is the current SPI clock. TFT_eSPI supports higher values, but ESP32 HSPI is rated to 80MHz. Pushing beyond this risks signal integrity issues on the CYD board's unshielded traces. Not recommended without oscilloscope validation.

---

## What Actually Limits FPS

For cached ROMs: **CPU emulation time** is the bottleneck (~12ms).

For large uncached ROMs: **SD bank-switch latency** is the bottleneck (~5ms per miss, multiple misses per second on 256KB+ ROMs).

DMA would only meaningfully help cached ROMs. Large ROM performance requires either a bigger cache (not feasible without PSRAM) or a prefetch strategy (see [[Future Work]]).

---

*Next: [[Future Work]]*