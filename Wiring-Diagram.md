# Wiring Diagram

## Full Pinout

```
ESP32-32E (CYD Board)
========================

                    ┌─────────────────┐
                    │   ESP32-32E     │
                    │   CYD Board     │
         SD_SCK ────┤ GPIO 18         │
        SD_MISO ────┤ GPIO 19         │
        SD_MOSI ────┤ GPIO 23         │
          SD_CS ────┤ GPIO 5          │
                    │                 │
       TFT_MOSI ────┤ GPIO 13  (HSPI) │ (built-in)
       TFT_SCLK ────┤ GPIO 14  (HSPI) │ (built-in)
       TFT_MISO ────┤ GPIO 12  (HSPI) │ (built-in)
         TFT_CS ────┤ GPIO 15         │ (built-in)
         TFT_DC ────┤ GPIO 2          │ (built-in)
         TFT_BL ────┤ GPIO 27         │ (built-in)
                    │                 │
       Controller ──┤ BLE (wireless)  │
                    └─────────────────┘
```

---

## SD Card Wiring

The SD card uses the **VSPI** hardware SPI bus.

| SD Card Pin | ESP32 GPIO | Wire Color (suggested) |
|---|---|---|
| SCK | 18 | Yellow |
| MISO | 19 | Blue |
| MOSI | 23 | Green |
| CS | 5 | White |
| VCC | 3.3V | Red |
| GND | GND | Black |

> Use a **MicroSD breakout board** if wiring externally. The CYD has a built-in SD slot wired to these pins already.

---

## Display Wiring

The ST7796 TFT display is **built into the CYD board** and pre-wired. No manual connections needed. Listed here for reference only.

| TFT Pin | ESP32 GPIO | Bus |
|---|---|---|
| MOSI | 13 | HSPI |
| SCLK | 14 | HSPI |
| MISO | 12 | HSPI |
| CS | 15 | — |
| DC | 2 | — |
| BL (backlight) | 27 | — |
| RST | — | (not connected) |

---

## SPI Bus Isolation

Two separate hardware SPI buses are used. **Never connect SD and display to the same bus.**

| Bus | Peripheral | Speed | GPIO Pins |
|---|---|---|---|
| HSPI | ST7796 Display | 80MHz | 12, 13, 14, 15 |
| VSPI | MicroSD Card | 25MHz | 5, 18, 19, 23 |

---

## Controller

The 8BitDo Micro connects wirelessly over BLE. No wiring required. Pair by holding **Start+Y** until the LED blinks fast.

---

## Power

Power the CYD board via the **USB-C port**. A standard 5V USB power bank or phone charger works fine. Current draw is approximately 200–300mA during gameplay.

---

*See also: [[Hardware Setup]] for TFT_eSPI configuration*