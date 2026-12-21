# Yamaha PCM ICs

## What is it?

Generic PCM ICs used in various Yamaha devices

## Chips

### MultiPCM / YMW258-F

A sampler, featured in MU5 and TG100.
Also early revisions of Sega Model 2 arcade, before it was replaced with 2xSCSP.

Features:
- Possible FM functionality (unlikely; no die shot to either prove or disprove this claim)
- 21 bits of addressable space. Both units supply full 2/2 megabytes of waves to the chip.
- 2 sample formats (8- and 12-bit); curiously enough, the middle byte of 3 in 12-bit sample mode should be nibble-swapped for proper sound: `AA BA BB`
- 28 voices
- 5-stage 16-speed hardware envelope: Attack, Decay 1, Sustain, Decay 2, Release
- Rate Correction for evelope speed correction
- Hardware LFO with 8 speed and depth settings for vibrato and tremolo
- Linear sample interpolation
- Absolutely no effects

### SCSP // YMF292

Clusterfuck of a sound chip. Paired with a DSP in Sega Saturn and can address up to 512k of sample memory.

FM can bleed outside its waveform bounds and read into outside memory.

Features:
- 32 "slots"; Each slot can take 2 FM inputs and select from past or current modulation sample.
- Samples up to 65536 long
- Support for 16-bit and 8-bit samples; note: little-endian for both 8-bit and 16-bit
- 512k sample memory addressable
- 5-stage 32-speed envelope
- Rate Correction for envelope speed correction
- Linear sample interpolation; note: only for output, modulation uses nearest neighbour

### M3 // YM7119

AWM tone generator and digital filter used inside SY77/99 along with OPS3.
Seems reprogrammable.

Features:
- 16 PCM voices with linear interpolation
- Reverse playback
- Can address 24 bits of memory

### OPRW // YM3602

Used in Yamaha V50, along with 2 OPZ2s

Features:
- 8 voices
- 25khz output rate
- Stereo, 7 panpot settings
- 16 volume levels
- Loop point support
- Up to 512kb of samples addressable
- Hardware envelope
- Support for 8-bit PCM and 8-bit DPCM

---