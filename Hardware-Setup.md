# Hardware Setup

## Required Components

| Component | Details |
|---|---|
| **Board** | ESP32-32E (CYD — Cheap Yellow Display) |
| **Display** | ST7796 480x320 TFT (built-in on CYD) |
| **Storage** | MicroSD card (FAT32 formatted) |
| **Controller** | 8BitDo Micro (must be in **Switch mode**: hold Start+Y to pair) |

> The case in the demo is cardboard and hot glue. No 3D printer required.

---

## SD Card Wiring

The SD card runs on the **VSPI** bus, isolated from the display.

| SD Card Pin | ESP32 Pin |
|---|---|
| SCK | 18 |
| MISO | 19 |
| MOSI | 23 |
| CS | 5 |

> **Important:** The SD card slot spring on the CYD board is loose — push the card in firmly until you feel it seat.

---

## TFT_eSPI Configuration

The display runs on the **HSPI** bus. You **must** configure `User_Setup.h` inside the TFT_eSPI library folder before compiling, or you will get a white screen.

```cpp
#define ST7796_DRIVER
#define TFT_CS   15
#define TFT_DC    2
#define TFT_MOSI 13
#define TFT_SCLK 14
#define TFT_MISO 12
#define TFT_RST  -1
#define TFT_BL   27
#define SPI_FREQUENCY       40000000
#define SPI_READ_FREQUENCY  20000000
```

### Why Two Separate SPI Buses?

Display and SD **cannot share a SPI bus** on this hardware. Attempting to share HSPI between them causes display corruption and timing conflicts due to the lack of proper CS arbitration at high speeds.

| Bus | Device | Speed |
|---|---|---|
| HSPI | ST7796 Display | 80MHz |
| VSPI | MicroSD Card | 25MHz (negotiated from 400kHz init) |

---

## Controller Pairing

The 8BitDo Micro must be in **Switch mode**:

1. Hold **Start + Y** until the LED blinks rapidly
2. The controller will appear to Bluepad32 and connect automatically
3. If the D-Pad stops responding, re-pair by holding Start+Y again

> **X mode will not work.** Bluepad32 only recognizes the controller in Switch mode.

---

*Next: [[Getting Started]]*