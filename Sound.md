# Sound

DASH OS currently has no audio output. This page explains why, what it would take to add it, and the current state of audio support in peanut-gb.

---

## Current Status

**No sound.** The CYD board has no audio hardware — no DAC, no amplifier, no speaker. The ESP32 chip itself supports I2S audio output, but the CYD board doesn't break out those pins to any onboard audio component.

---

## Why It's Missing

The CYD board was designed as a display development board, not a handheld console. It has:
- A 480x320 TFT display
- An SD card slot
- USB-C for power and programming
- No audio output of any kind

Adding sound requires external hardware.

---

## What It Would Take

### Hardware

At minimum, an I2S DAC breakout board and a small speaker or headphone jack. Common options:

| Component | Notes |
|---|---|
| MAX98357A | I2S amplifier + speaker driver, ~$2, mono output |
| PCM5102A | I2S DAC with headphone output, ~$5, stereo |
| PT8211 | Simple I2S DAC, ~$1, requires external amp |

Wiring requires 3 GPIO pins for I2S (BCLK, LRCLK, DATA) plus power. The CYD board has available GPIO pins, but physical routing and the cardboard case would need modification.

### Software

peanut-gb **does** support audio callbacks. The library includes an audio interface that fires once per audio sample with the current APU (Audio Processing Unit) output. Implementing audio requires:

1. Registering the audio callback with peanut-gb
2. Buffering audio samples in a ring buffer
3. Outputting samples to the I2S peripheral via DMA

The Game Boy APU produces audio at ~65,536 Hz (the CPU clock / 64). Most implementations downsample to 22,050 Hz or 44,100 Hz for output.

### Memory Concern

An audio ring buffer at 22,050 Hz with 16-bit stereo samples requires approximately:

```
22050 samples/sec x 2 channels x 2 bytes x 0.05 sec buffer = ~4.4KB
```

That's within the remaining ~11KB heap budget, but would be tight alongside any other future additions. See [[Architecture]] for the full memory layout.

### CPU Concern

Audio mixing and I2S DMA add CPU overhead. On a heavily loaded frame (large ROM, frequent bank switches), this could push frame time over budget and drop below 60 FPS on ROMs that currently run perfectly. Profiling would be needed.

---

## peanut-gb Audio Interface

The relevant callback from peanut-gb (for reference):

```c
// Register in gb_init():
gb_init_audio(&gb, audio_callback);

// Your callback:
void audio_callback(struct gb_s *gb, GB_audio_frame_t *audio) {
  // audio->left  = left channel sample  (-128 to 127)
  // audio->right = right channel sample (-128 to 127)
  // Called once per audio frame (~65536 times per second)
}
```

---

## Summary

Sound is technically feasible but requires external hardware and careful memory/CPU management. It's not on the current roadmap, but the emulation core supports it. If you build it, see [[Contributing]] for how to submit it.