# Glossary

Technical terms used throughout this wiki and the codebase.

---

**Bank Switching**
The Game Boy cartridge ROM is divided into 16KB segments called banks. The CPU can only address one bank at a time (plus bank 0 which is always visible). When a game needs code or data from a different bank, it triggers a bank switch — the hardware swaps in the new bank. DASH OS handles this by loading the requested bank from the SD card into `bank1Cache`.

---

**bank0Cache**
A 16KB RAM buffer that permanently holds bank 0 of the loaded ROM. Bank 0 is always accessible to the Game Boy CPU, so it never needs to be evicted from cache. Allocated at boot before anything else fragments the heap.

---

**bank1Cache**
A 16KB RAM buffer used as an LRU (Least Recently Used) cache for ROM banks 1 and above. When a bank is needed that isn't cached, it's loaded from the SD card into this buffer, evicting whatever was there before.

---

**Bluepad32**
An open-source library that adds Bluetooth gamepad support to the ESP32. It runs its own BT stack and is incompatible with the standard ESP32 BLE libraries. A critical quirk: Bluepad32 allocates ~47KB of heap before `setup()` runs, which affects the memory budget and boot initialization order.

---

**cram**
Cartridge RAM — an 8KB buffer holding the game's save data (SRAM). Written to a `.sav` file on the SD card every 10 seconds and on manual exit. Compatible with any battery-backed Game Boy game.

---

**CYD (Cheap Yellow Display)**
The informal name for the ESP32-32E development board that includes a built-in 480x320 TFT display. Named for its yellow PCB color. Costs roughly $4 shipped. The board used by DASH OS.

---

**DMG**
"Dot Matrix Game" — the original Game Boy hardware (the grey brick). DMG ROMs use 4 shades of grey (or green on the original screen). DASH OS has full DMG support. In the context of palettes, DMG mode means the 4-shade greyscale rendering with a user-selectable color tint.

---

**DMA (Direct Memory Access)**
A hardware feature that allows data to be transferred between memory and peripherals (like the SPI display) without tying up the CPU. A potential future optimization — while the DMA controller pushes the framebuffer to the display, the CPU could simultaneously be emulating the next frame. See [[Future Work]].

---

**fbuf**
The 46KB framebuffer — a `uint16_t` array of 160×144 pixels in RGB565 format. The emulator renders all scanlines here during `gb_run_frame()`, then the entire buffer is sent to the display in one SPI transaction via `pushFrame()`.

---

**GBC**
Game Boy Color — Nintendo's 1998 upgrade to the original Game Boy. GBC ROMs can use a full color palette. DASH OS loads GBC ROMs but falls back to DMG palette rendering due to how peanut-gb surfaces pixel data. See [[Known Issues]].

---

**gbp**
The main peanut-gb emulator state struct (`struct gb_s`). Holds all CPU registers, memory state, timing state, and emulator configuration. Allocated at boot and kept in RAM for the duration of gameplay.

---

**Heap Fragmentation**
When memory is allocated and freed in different sized chunks, the available RAM becomes broken into non-contiguous pieces. Even if the total free memory is large enough, a single large allocation (like a 46KB framebuffer) may fail because no single contiguous block is available. On ESP32 with Bluepad32, the heap is already fragmented before `setup()` runs.

---

**HSPI**
One of the two hardware SPI buses on the ESP32. Used exclusively for the ST7796 display in DASH OS. Hardware SPI is orders of magnitude faster than software (bit-banged) SPI.

---

**IRAM_ATTR**
A GCC attribute that places a function or variable in the ESP32's Internal RAM instead of flash memory. Flash is accessed through a cache; IRAM is always directly available. Applied to `gb_rom_read` and `lcd_draw_line` because they are called thousands of times per frame and cache misses would measurably reduce FPS.

---

**lbuf**
A 1KB line buffer used during 2x scale rendering. Holds one scaled scanline (320 pixels × 2 bytes) before it is written into `fbuf`.

---

**LRU (Least Recently Used)**
A cache eviction policy where the item that hasn't been accessed for the longest time is replaced first. DASH OS uses a simple LRU counter to manage `bank1Cache` — though with only one cache slot for banks 1+, LRU effectively means "replace whatever is currently cached."

---

**peanut-gb**
The open-source Game Boy emulation core that powers DASH OS. A single-header C library implementing the DMG CPU, memory controller, LCD, and timer. MIT licensed. Does not natively expose GBC palette data through its rendering callback.

---

**RGB565**
A 16-bit pixel format where red uses 5 bits, green uses 6 bits, and blue uses 5 bits. Used by the ST7796 display and stored in `fbuf`. Each pixel is 2 bytes, making the full 160×144 framebuffer exactly 46,080 bytes.

---

**ROM Bank**
A 16KB segment of a Game Boy ROM file. Small ROMs (32KB) have 2 banks. Larger ROMs have more. The Game Boy's memory mapper (MBC chip) handles bank switching in hardware; peanut-gb emulates this and triggers `gb_rom_read` callbacks when the CPU needs data from a specific address.

---

**SRAM**
Static RAM — both the ESP32's internal memory (520KB total, ~103KB usable after BT stack) and the Game Boy cartridge's save memory (emulated by `cram`). Not to be confused with PSRAM, which is external and not present on the CYD board.

---

**ST7796**
The display controller IC in the CYD board's built-in TFT screen. Drives a 480×320 pixel display. Communicates over SPI. The `pushColors()` function in TFT_eSPI sends pixel data to this chip.

---

**TFT_eSPI**
Arduino library by Bodmer for driving TFT displays on ESP32/ESP8266. Used to communicate with the ST7796. Requires manual configuration via `User_Setup.h`. Has a quirk with `USE_HSPI_PORT` where internal byte-swapping interacts with the `swap` parameter of `pushColors()`.

---

**VSPI**
The second hardware SPI bus on the ESP32. Used exclusively for the MicroSD card in DASH OS. Kept separate from HSPI to avoid timing conflicts.