# Changelog

---

## v1.0 — Initial Release (2026)

The first complete, stable build after 60+ hours of development.

**Core Features**
- Game Boy (DMG) emulation via peanut-gb
- Basic GBC ROM support with DMG palette fallback
- 60 FPS on small ROMs (32–64KB, fully cached)
- 15–25 FPS on medium/large ROMs via 2-bank LRU cache

**Display**
- ST7796 480x320 TFT support via TFT_eSPI
- Full framebuffer architecture (single 46KB SPI burst per frame)
- 1x and 2x scale modes
- 6 DMG color palettes: Amber, Classic, Pocket, Light, Neon, Cyan
- 14 UI color themes

**Input**
- 8BitDo Micro controller via Bluepad32 BLE
- Full D-Pad and button mapping

**Storage**
- MicroSD ROM browser
- SRAM auto-save every 10 seconds
- Manual save on B+A exit
- Per-ROM `.sav` files

**UI**
- Floppy disk ROM menu with typing animation
- Per-ROM play time and last saved timestamp
- Favorites system
- Stats overlay (FPS, heap, speedrun timer)
- Settings menu with full configuration

**Easter Eggs**
- Konami code rainbow mode
- Snake game via credits
- Dev mode (Select x10)
- Matrix mode (X+Y+Start hold)
- Speedrun timer (Start+Select+B+A)

---

**Critical Bugs Fixed During Development**
- White screen on boot (SD init order)
- 0.1–2 FPS (framebuffer + SD speed negotiation)
- Screen tearing (full framebuffer architecture)
- Heap exhaustion on reset (allocation order)

---

*See [[Optimization Log]] for the full engineering history*