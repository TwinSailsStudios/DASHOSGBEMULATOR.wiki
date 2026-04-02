# DASH OS — Game Boy Emulator for ESP32 (CYD)

> A feature-rich Game Boy / Game Boy Color emulator built for the ESP32-32E "Cheap Yellow Display" board.
> Runs from an SD card with a wireless controller, themed UI, save states, and easter eggs.
> *By Pratik Dash — [@TwinSailsStudios](https://github.com/TwinSailsStudios)*

---

**[Project Website](https://twinsailsstudios.github.io/DASHOSGBEMULATOR/)** | **[Watch Demo](https://imgur.com/O46zO3Y)**

---

## Wiki Pages

| Page | Description |
|---|---|
| [[Hardware Setup]] | Components, wiring, and TFT_eSPI configuration |
| [[Getting Started]] | Dependencies, flashing, and pairing your controller |
| [[Controls & Features]] | Button mapping, UI features, and easter eggs |
| [[Architecture]] | Memory layout, boot order, and key design decisions |
| [[Optimization Log]] | Every optimization attempted — what worked and what failed |
| [[Performance]] | FPS benchmarks, metrics, and theoretical ceiling |
| [[Future Work]] | Open engineering questions and planned improvements |
| [[Known Issues]] | Current limitations and workarounds |

---

## Quick Specs

| | |
|---|---|
| **MCU** | ESP32-D0WD-V3 @ 240MHz, 520KB SRAM (no PSRAM) |
| **Display** | ST7796 480x320 TFT via HSPI @ 80MHz |
| **Storage** | MicroSD via VSPI @ 25MHz |
| **Input** | 8BitDo Micro via Bluepad32 BLE |
| **Core** | peanut-gb (DMG + basic GBC) |
| **Max FPS** | ~60 FPS (1x scale, small ROM) |

---

## Performance At a Glance

| ROM Size | Scale | FPS | Verdict |
|---|---|---|---|
| 32KB (Tetris) | 1x | 60 | Perfect |
| 64KB (Super Mario Land) | 1x | 60 | Perfect |
| 128KB (Kirby) | 1x | 15–20 | Playable |
| 256KB+ | 1x | 12–18 | Choppy |

---

*Built with cardboard, hot glue, and no sleep — 2026*