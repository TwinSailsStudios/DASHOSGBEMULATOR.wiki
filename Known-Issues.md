# Known Issues

## Active Limitations

### GBC Color Support

Game Boy Color ROMs load and run, but use the DMG palette fallback for rendering. True GBC color requires either a different emulation core or modifications to peanut-gb's palette callback system. See [[Future Work]] for the full analysis.

**Workaround:** GBC games are still playable in DMG palette mode. Use the Pocket or Classic palette in settings for best readability.

---

### Large ROM Performance

ROMs larger than 64KB cannot be fully cached in RAM and fall back to the 2-bank LRU cache. Bank switches require an SD read (~5ms each), which reduces FPS on games with frequent bank switching.

| ROM Size | FPS Range |
|---|---|
| 32–64KB | 60 FPS (cached) |
| 128KB | 15–20 FPS |
| 256KB+ | 12–18 FPS |

**Workaround:** Enable Performance Mode in settings (1x scale + frame skip 8) to recover smooth gameplay on larger ROMs at the cost of visual detail.

---

### SD Card Seating

The spring-loaded SD card slot on the CYD board is loose. A card that isn't fully seated will fail to mount, and the emulator will show no ROMs in the menu.

**Workaround:** Push the SD card in firmly until you feel a definitive click. If ROM menu is empty after boot, press B+A to return to the menu and re-check the card.

---

### 8BitDo Micro Must Be in Switch Mode

The controller will not be recognized in X mode or any other pairing mode. Bluepad32 only detects it in Switch mode.

**Workaround:** If the D-Pad isn't responding, hold Start+Y until the LED blinks rapidly to re-pair in Switch mode. This may need to be done after each battery cycle.

---

### No PSRAM — Hard Memory Ceiling

The ESP32-32E used in the CYD board has no PSRAM. All data must fit in 520KB of internal SRAM, with only ~103KB available after the BT stack runs. This hard ceiling prevents larger bank caches, additional palettes, or more sophisticated pre-loading strategies without PSRAM hardware.

**Workaround:** None — hardware limitation. An ESP32 board with PSRAM (e.g., ESP32-WROVER) would allow much larger ROM caches but requires hardware changes.

---

## Resolved Issues (Historical)

| Issue | Resolution |
|---|---|
| White screen on boot | Fixed by allocating all buffers before `SD.begin()` |
| 0.1–2 FPS | Fixed by framebuffer architecture + SD speed negotiation |
| Screen tearing | Fixed by full framebuffer (no partial rendering) |
| SD card not found after reset | Fixed by correct boot initialization order |

For the full history of bugs and fixes, see [[Optimization Log]].