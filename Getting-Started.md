# Getting Started

## Dependencies

Install these libraries in Arduino IDE before compiling:

| Library | Source |
|---|---|
| TFT_eSPI | [github.com/Bodmer/TFT_eSPI](https://github.com/Bodmer/TFT_eSPI) |
| Bluepad32 for Arduino (ESP32) | [github.com/ricardoquesada/bluepad32](https://github.com/ricardoquesada/bluepad32) |
| peanut_gb.h | [github.com/deltabeard/Peanut-GB](https://github.com/deltabeard/Peanut-GB) — place in sketch folder |

> **Toolchain:** esp32-bluepad32 v4.1.0, GCC 8.4.0

---

## Setup Steps

### 1. Clone and Open

```
git clone https://github.com/TwinSailsStudios/DASHOSGBEMULATOR
```

Open `GB_Emulator.ino` in Arduino IDE.

### 2. Configure TFT_eSPI

Edit `TFT_eSPI/User_Setup.h` — see [[Hardware Setup]] for the exact values. This step is required or you will get a white screen on boot.

### 3. Prepare the SD Card

- Format as **FAT32**
- Copy `.gb` or `.gbc` ROM files to the **root directory**
- Push the card firmly into the CYD slot

### 4. Flash

Select your ESP32 board in Arduino IDE and upload. No special flash settings needed.

### 5. Pair the Controller

Hold **Start + Y** on the 8BitDo Micro until the LED blinks fast. It will connect via Bluepad32 BLE.

---

## Project Structure

```
GB_Emulator/
├── GB_Emulator.ino   # Main sketch
└── peanut_gb.h       # Game Boy emulation core (download separately)
```

---

## Critical Boot Order

The emulator's initialization sequence is **load-bearing** and must not be changed. See [[Architecture]] for the full explanation, but the order is:

1. `malloc()` all large buffers
2. `SD.begin()`
3. `tft.init()`
4. `BP32.setup()`

Deviating from this order causes white screens, SD failures, or heap corruption.

---

## ROM Compatibility

| Format | Support |
|---|---|
| `.gb` (DMG) | Full support |
| `.gbc` (Game Boy Color) | Basic — uses DMG palette fallback |

Battery-backed saves (Pokemon, Zelda, etc.) are fully supported via `.sav` files on the SD card.

---

*Next: [[Controls & Features]]*