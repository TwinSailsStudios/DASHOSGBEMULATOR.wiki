# Credits & Acknowledgements

DASH OS wouldn't exist without these projects and the people behind them.

---

## Emulation Core

**[peanut-gb](https://github.com/deltabeard/Peanut-GB)** by deltabeard.
The single-header Game Boy DMG emulator that powers everything. MIT licensed, well-documented, and small enough to fit on a microcontroller. The entire emulation core — CPU, memory controller, LCD timing, and cartridge handling — comes from this library.

---

## Libraries

**[TFT_eSPI](https://github.com/Bodmer/TFT_eSPI)** by Bodmer.
The display driver library for the ST7796 TFT. Handles all SPI communication with the display, including the single-burst `pushColors()` call that makes 60 FPS possible. Highly optimized and battle-tested across dozens of display controllers.

**[Bluepad32](https://github.com/ricardoquesada/bluepad32)** by Ricardo Quesada.
Bluetooth gamepad support for ESP32. Makes the 8BitDo Micro work as a wireless controller without any additional hardware. A surprisingly deep library that supports dozens of controllers across multiple Bluetooth protocols.

---

## Hardware

**Espressif Systems** — the ESP32-D0WD-V3 chip at the heart of the CYD board. 240MHz dual-core Xtensa LX6 with 520KB SRAM for roughly $2 of silicon.

**The "CYD" (Cheap Yellow Display) community** — the open documentation and pinout resources for the ESP32-32E development board that made this project possible without a schematic.

---

## Tools

**Arduino IDE** + **esp32-bluepad32 v4.1.0 board package** — the entire project compiles and flashes from Arduino IDE. No PlatformIO, no CMake.

**GCC 8.4.0 (Xtensa target)** — the compiler. Finicky about variable declarations (C89 style required) but the optimization flags (`O3`, `unroll-loops`, `IRAM_ATTR`) made a measurable difference.

---

## Built By

**Pratik Dash** — [@TwinSailsStudios](https://github.com/TwinSailsStudios)

Started from zero with an Arduino kit in December 2025. 60+ hours of debugging, optimization, and cardboard engineering. The full story is in the [[Build Log]].

---

*Open source. Use it, fork it, build on it.*