# Build Log

The story of how DASH OS went from zero to 60 FPS on a $4 chip in a cardboard case.

---

## December 2025 — Starting from Zero

Started with an Arduino kit and no prior ESP32 experience. The goal was simple: get a Game Boy emulator running on the Cheap Yellow Display board. The CYD is an ESP32-32E with a built-in 480x320 TFT for about $4 shipped — seemingly perfect for a handheld emulator.

The first milestone was just getting anything to display. TFT_eSPI took a few hours to configure correctly — the `User_Setup.h` file has dozens of options and choosing the wrong driver or pin assignment produces nothing but a white screen.

---

## The First White Screen

After getting the display working standalone, adding the SD card broke everything. White screen again.

This one took a long time to debug. The root cause turned out to be heap fragmentation: Bluepad32's Bluetooth stack was allocating ~47KB of memory *before* `setup()` even ran, inside Arduino's `main()`. By the time `setup()` executed and tried to allocate the 46KB framebuffer and other buffers, the heap was already fragmented — contiguous blocks didn't exist.

The fix was unintuitive: allocate *everything* before initializing the SD card. By calling `malloc()` for all large buffers first, while the heap was still clean, each allocation succeeded. Then `SD.begin()` could find the remaining contiguous space for its FAT buffers.

**Lesson:** On constrained embedded systems, initialization order is part of the program logic, not just housekeeping.

---

## 0.1 FPS

With the display and SD working, the emulator loaded ROMs — but ran at roughly 0.1 FPS. Each frame took about 10 seconds.

The profiling revealed two separate causes:

**Cause 1: Per-byte SD reads.** The ROM read callback was fetching one byte at a time from the SD card. Each byte was a separate SPI transaction. For a 16KB ROM bank, that was 16,384 transactions at ~450ms total. The fix was loading the entire 16KB bank in a single `romf.read()` call (~5ms). 12.8x speedup from one change.

**Cause 2: Per-scanline TFT pushes.** After each of the Game Boy's 144 scanlines, the code was calling `tft.pushColors()` to send that line to the display. 144 SPI transactions per frame stalled the CPU constantly. The fix was a full framebuffer: render all 144 lines into a 46KB RAM buffer, then push the entire frame in one burst. This dropped frame time from ~110ms to ~16ms.

With both fixes in place, Tetris hit 60 FPS.

---

## The Memory Ceiling

After the framebuffer worked, the natural next idea was to add more ROM cache. A third bank slot (another 16KB) seemed like an easy win for larger ROMs.

It wasn't. Total allocation went from ~92KB to ~108KB. The ESP32 only has ~103KB of contiguous heap available after Bluetooth starts. The `malloc()` calls technically succeeded due to heap layout, but `SD.begin()` could no longer find space for its FAT buffers. The system entered a weird half-initialized state where the backlight GPIO would glitch, causing the screen to flash between black and lit.

Removing the third bank immediately fixed it. The memory budget was confirmed to be a hard limit, not a guideline.

---

## Failed GBC Color

With DMG running well, GBC color seemed like the next natural feature. The implementation seemed straightforward: declare a palette array, check if the ROM is GBC, look up colors from the palette instead of the DMG table.

What wasn't obvious: peanut-gb's `lcd_draw_line` callback always passes pixel values of 0–3, regardless of whether the game is DMG or GBC. The pixel values represent palette *indices*, not colors. For DMG, the emulator exposes the four shades through a simple lookup. For GBC, the actual color data lives in a separate palette system that peanut-gb doesn't surface through the same callback.

The result was a GBC palette array full of zeros (`0x0000` = black), causing frames to alternate between correct DMG rendering and entirely black frames. It looked like a strobing glitch.

The GBC color problem is still open. It requires either a separate palette callback hook or modifications to peanut-gb. See [[Future Work]].

---

## The Case

With the software stable, a case was needed. No 3D printer, so cardboard and hot glue. Cut pieces to fit the CYD board, left holes for the USB port and SD slot, and glued it together. It looks like what it is. It works.

Total build time: 60+ hours over December 2025 into early 2026.

---

## Result

- 60 FPS on small ROMs (Tetris, Super Mario Land)
- 15–25 FPS on medium ROMs (Kirby, Zelda)
- Working save system compatible with any battery-backed GB game
- ROM browser with per-game stats and favorites
- 14 UI themes, 6 DMG palettes, settings menu
- Five easter eggs
- Cardboard case

---

*See [[Optimization Log]] for every technical detail of what worked and what didn't*