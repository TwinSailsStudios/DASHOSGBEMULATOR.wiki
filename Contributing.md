# Contributing

Contributions are welcome. Here's how to help.

---

## Ways to Contribute

**Test ROMs and report results**
The easiest way to help. Flash the firmware, test a game, and add your results to the [[ROM Compatibility List]]. Include the game name, ROM size, FPS at 1x, and whether saves work.

**Report bugs**
Open an issue on GitHub with:
- What you expected to happen
- What actually happened
- Your hardware (SD card brand/size, controller firmware version)
- Serial monitor output if available

**Submit code**
Fork the repo, make your changes, and open a pull request. Please read the code style requirements below before writing any code.

---

## Code Style Requirements

This project runs on GCC 8.4.0 targeting Xtensa (ESP32). A few quirks to be aware of:

1. **Declare all variables at the top of functions** — C89-style. Required for this GCC version and makes debugging easier.
2. **No non-ASCII characters in comments** — they cause compile errors on this toolchain. ASCII only.
3. **Use existing buffer names** — `fbuf`, `bank0Cache`, `bank1Cache`, `cram`, `gbp`, `lbuf`. Don't rename them.
4. **Always check `malloc()` return values** — a silent NULL causes confusing hardware symptoms (backlight flashing, etc.). Every allocation needs a NULL check.

```cpp
// Example of correct style:
void myFunction() {
  uint8_t  *buf = NULL;   /* declare at top */
  uint32_t  size = 0;
  int       i = 0;

  size = 1024;
  buf = (uint8_t*)malloc(size);
  if (!buf) {
    Serial.println("malloc failed");  /* always check */
    return;
  }

  for (i = 0; i < size; i++) {  /* loop variable declared at top */
    buf[i] = 0;
  }

  free(buf);
}
```

---

## Memory Budget

**Do not exceed ~90KB total heap allocation.** The hard ceiling is ~103KB, and going over causes cascading failures that are very hard to debug. Before adding any new buffer, check `ESP.getMaxAllocHeap()` at runtime.

Current allocation: ~92KB. Available for new features: ~11KB.

See [[Architecture]] for the full memory layout.

---

## Open Problems

Looking for something specific to work on? See [[Future Work]] for the list of unsolved engineering challenges, including DMA double-buffering, ROM prefetching, and GBC color support.

---

## License

The emulator core is [peanut-gb](https://github.com/deltabeard/Peanut-GB) (MIT License). The rest of the project is open source. ROM files are not included and are the property of their respective copyright holders — only use ROMs you own.