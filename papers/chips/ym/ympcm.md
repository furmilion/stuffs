# Yamaha PCM ICs

## What is it?

Generic PCM ICs used in various Yamaha devices

## Chips

### MultiPCM / YMW258-F

A sampler, featured in MU5 and TG100.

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