# Troubleshooting

---

## White Screen on Boot

**Symptoms:** Display backlight turns on but screen stays white. Nothing loads.

**Causes & Fixes:**

1. **TFT_eSPI not configured** — the most common cause. Open `TFT_eSPI/User_Setup.h` and confirm it matches the values in [[Hardware Setup]] exactly.
2. **Wrong boot order** — if you modified `setup()`, make sure all `malloc()` calls happen before `SD.begin()`. See [[Architecture]].
3. **SD card not seated** — push it in firmly until it clicks. A loose card causes `SD.begin()` to fail silently, which can trigger a white screen.
4. **Bad `malloc()`** — if heap is exhausted, buffers return NULL. Add a serial check:
```cpp
if (!fbuf) { Serial.println("fbuf malloc failed"); while(1); }
```

---

## No ROMs in the Menu

**Symptoms:** ROM menu loads but shows no cartridges.

**Fixes:**
1. Confirm SD card is FAT32 formatted
2. ROM files must be in the **root directory** — not inside any folder
3. Files must end in `.gb` or `.gbc` (lowercase)
4. Push the SD card in firmly — the CYD spring slot is loose
5. Try a different SD card (some cards are incompatible at 25MHz — try setting init speed to 20MHz)

---

## Controller Not Connecting

**Symptoms:** Bluetooth connects but inputs don't register, or controller is never found.

**Fixes:**
1. Make sure the 8BitDo Micro is in **Switch mode** — hold Start+Y until LED blinks fast
2. X mode, Android mode, and D-Input mode will **not** work with Bluepad32
3. If it was previously paired in a different mode, hold the pair button for 3+ seconds to clear the pairing, then re-pair in Switch mode
4. Check serial output — Bluepad32 logs connection events at boot

---

## D-Pad Not Responding

**Symptoms:** Controller connects (LED solid) but D-Pad inputs are ignored.

**Fix:** The controller paired in the wrong mode. Hold **Start+Y** to re-pair in Switch mode. This often happens after a battery swap.

---

## Game Saves Not Persisting

**Symptoms:** Progress is lost after powering off.

**Fixes:**
1. Always exit via **B+A** — this triggers a manual save before returning to the ROM menu
2. Check that the SD card has write permissions (not locked)
3. Confirm a `.sav` file appears in the SD root after playing
4. Auto-save runs every 10 seconds — wait at least 10 seconds before powering off

---

## Very Low FPS (Under 20)

**Symptoms:** Game runs slowly even on small ROMs like Tetris.

**Causes & Fixes:**
1. **SD still at 400kHz** — confirm the speed renegotiation in `setup()` is present. See [[Architecture]].
2. **Framebuffer not being used** — confirm `pushFrame()` calls `tft.pushColors(fbuf, GB_W * GB_H, true)` as a single call, not in a loop
3. **Large ROM with no cache** — ROMs over 64KB fall back to SD streaming. Enable Performance Mode in settings (X+Y → Performance Mode)
4. **Scale set to 2x** — 2x drops FPS roughly in half. Switch to 1x in settings

---

## Screen Tearing / Rendering Artifacts

**Symptoms:** Horizontal lines, flickering, or partial frames visible.

**Cause:** The framebuffer was bypassed or modified incorrectly.

**Fix:** Ensure `lcd_draw_line` only writes to `fbuf` in RAM and never calls any TFT functions directly. All TFT writes must happen exclusively in `pushFrame()`.

---

## SD Card Not Found After Reset

**Symptoms:** Works on first boot, fails after pressing reset.

**Cause:** Software reset (`esp_restart()`) does not fully reinitialize the SPI bus state.

**Fix:** Power cycle the board (unplug and replug USB) instead of using the reset button. This is a known hardware quirk of the CYD board.

---

## Backlight Flashing / Black and White Flickering

**Symptoms:** Screen rapidly alternates between black and a lit state.

**Cause:** This is the error signal from the heap guard code — a `malloc()` returned NULL.

**Fix:** You are out of heap. Check total allocations — if you added any new buffers, the combined total likely exceeds ~103KB. Remove the addition or reduce an existing buffer size. See [[Architecture]] for the memory budget.

---

*See also: [[Known Issues]] for limitations that are not fixable*