# FAQ

---

**Does it play Pokemon?**

Yes. Pokemon Red, Blue, and Yellow all run and save correctly. Expect 12–18 FPS in the overworld due to the 256KB ROM size falling back to SD streaming. Enable Performance Mode for a smoother experience. Gold and Silver technically run but have no color and are choppier due to the 1MB ROM size.

---

**Can I use a different controller?**

Any controller supported by Bluepad32 should work in theory, but only the 8BitDo Micro in Switch mode has been tested. Check the [Bluepad32 supported controllers list](https://bluepad32.readthedocs.io/en/latest/supported_gamepads/) for compatibility. You may need to remap button indices in the code for other controllers.

---

**Why is Kirby slow but Tetris is smooth?**

Tetris is 32KB and fits entirely in RAM — zero SD reads during gameplay. Kirby is 128KB, which doesn't fit in the available heap, so the emulator streams ROM banks from the SD card on demand. Each bank switch costs ~5ms of SD read time. See [[Performance]] for the full breakdown.

---

**Can I use a different ESP32 board?**

Yes, but the pin definitions in `User_Setup.h` and the SD wiring will need to change to match your board. The emulator code itself is not CYD-specific. If your board has PSRAM, you could significantly expand the ROM cache — that would be a meaningful improvement for large ROMs.

---

**Does it support Game Boy Color?**

Partially. GBC ROMs load and run, but display in DMG palette mode (no color). Full GBC color requires changes to how peanut-gb surfaces palette data — it's an open problem. See [[Future Work]] for the details.

---

**Can I add my own color theme?**

Yes. The 14 themes are defined as hex color values in the source. Find the theme array in `GB_Emulator.ino` and add your own entry. Themes affect the UI only — not the game display (that's controlled by the DMG palette setting).

---

**Will it run on a CYD board with a different display driver?**

The code is written for the ST7796 driver specifically. CYD boards with ILI9341 or other drivers will need `User_Setup.h` updated and may need adjustments to the `pushColors` call and resolution constants.

---

**How do I back up my saves?**

Saves are stored as `.sav` files in the root of your SD card, named after each ROM. Copy them off the SD card like any file. They are compatible with standard Game Boy emulator save formats.

---

**The screen is upside down / mirrored. How do I fix it?**

Add or modify the rotation setting in `tft.init()`:
```cpp
tft.setRotation(1);  // Try 0, 1, 2, or 3
```

---

**Can I play two players?**

No. Only one Bluepad32 controller is managed at a time, and Game Boy games are single-player by design (link cable games are not supported).

---

**Where's the sound?**

Not implemented. The ESP32 has no audio hardware on the CYD board, and adding an I2S DAC + amplifier would require additional components. peanut-gb does support audio callbacks — it's a possible future addition.

---

*Something not answered here? Open an issue on GitHub.*