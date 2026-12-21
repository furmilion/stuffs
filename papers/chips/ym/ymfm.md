# Yamaha YMxxxx series

## What is it?

YMxxxx is a series of general-purpose FM chips that Yamaha is known for.
Their chips could be found literally anywhere:
- Toy keyboards? Sure, YM2413 "OPLL" or its variations or YM3526 "OPL" is likely there.
- Professional synthesizers? DX7 has OPS and a couple of accompanying chips that generate sound, DX11 has YM2414 "OPZ" inside.
- Rack synthesizers? TX81Z has YM2414 "OPZ" inside it.
- Arcades? A whole range of arcades had YM2151 "OPM" inside, less had YM2203 "OPN", maybe both, or maybe even OPL thrown in the mix.
- Sound cards? Creative got you. Their early Soundblasters like the Sound Blaster had YM3812 "OPL2" inside, Sound Blaster Pro had two of them, and Sound Blaster Pro 2 upgraded to a single YMF262 "OPL3".
  AdLib also gets a mention here. Their AdLib had an OPL2, and AdLib Gold 1000 had an OPL3.

... aaaand a whole lot of other places!

Now to begin...

## Chips

### OPS (Operator Type-S) Family

#### OPS

Can also be called OPS1 as there is OPS2.

Used in the famous DX7 synthesizer.

By itself it cannot generate any sound. It requires EGS (Envelope Generator) for it to produce sound.
This is where all of the FM started. Their next chip, OPM, has all of that integrated so it only needs a clock, some power and a controller to tell it what to do.

FEATURES:
- 16 6-operator voices
- 96 operators
- External logic for literally everything
- Is famous

#### OPS2

Used in TX-802

Differences from predecessor unknown.
Requires EGS2 chip for envelopes.

#### OPS3

Used exclusively in SY-77/99 rackmount synths and their box module variants TG.
Responsible for the AFM section.

Requires EGM2 envelope generator companion chip.
Requires PAN panning processor companion chip.

Features:
- 16 6-operator voices
- 16 PCM voices
- FM voice now has additional 2 inputs for a voice from AWM part and noise input, and now has 3 feedback routes. Also has 16 different waves.


### OPM (Operator Type-M) Family

Classic sound of various arcades.

#### YM2151 // OPM

Yamaha's first integrated FM chip.

It is present in a lot of verious arcades and a few of their synths.

FEATURES:
- 8 4-operator FM voices with sine oscillators.
- Stereo sound (hard-panning)
- Noise on 4th operator of channel 8 (which nobody bothered to use)
- 1 global LFO with 4 wave shapes: sawtooth, square, triangle, noise
- 2 detunes: fine and coarse.
- Keycode frequency selection
- This and OPN chip family has per-operator enable masks, independent of channel's key ons.

##### YM2164 // OPP

A lesser known brother of OPM. Only adds per-channel TL Ramps into the mix. Used in an IBM-PC soundcard.
TL Ramps have per-operator switches.

##### YM???? // OPP2

A *very* rare variant of OPP about which nothing is known about. Speculated to be an intermediate version between OPP and OPZ.

#### YM2414 // OPZ

A lesser known successor to OPM. Used in TX81Z rack synth an in Korg Z3 guitar synthesizer.

FEATURES:
- 8 4-operator FM voices with 8 waveshapes: sine, triangle, and cut, alternate and absolute alternate variants thereof.
- Still stereo
- Got rid of noise generator enable bit; the generator however is still there.
- Additional global LFO with the same feature set as orevious one. tremolo and vibrato can use different LFOs.
- 2 additional global TL Ramps for software-controlled tremolo. Each channel only can use one of them. Additionally each operator has "tremolo sensetivity", a 2-bit value indicating how much of an effect tremolo has on that operator
- 2 additional bits in the sine wave LUT and 1 additional bit in the exponent LUT increasing the resolution of waves.
- Retains keycode-based frequency selection
- Per-operator fixed frequency mode with traditional block+fnum frequency selection, with frequency range down to 8hz
- EG Shift; shifts the base level of envelope generator
- "Reverb": 3-bit value that indicates how long does operator decay after reaching a low level and a key off. Value of 0 is none, value of 1 is longest, value of 7 is shortest.

##### YM2424 // OPZII

A rare variation of OPZ. Only extends the fixed frequency range down to 0hz

### OPN (Operator Type-N) Family

This is where the sound of Sega Genesis was born.

This is also where the OPM family has split into OPN and OPL.

#### YM2203 // OPN

A cheap chip, OPM with a significant set of its features stripped.

Also present in a handful of arcades, and is also seen as a sound expansion for PCs.

FEATURES:
- Traditional block+fnum frequency selection and far deeper frequency range
- Mono sound
- Gained Extended Channel 3 mode, which allows to key on/off operators independently and also control their frequencies. Can be used to gain unique tones.
- CSM (Composite Sine Modeling) mode now only affects channel 3 instead of the entire chip as with OPM family and first two of the OPL chips.
- LFO was nerfed to only have 9 speeds and is now only a sine wave
- Has a built-in YM2149 SSG, a clone of AY-3-8910
- Each FM operator now has an SSG-EG, which works like it does on the SSG part. It also speeds up the envelope significantly, allowing for tonal sound.

#### YM2608 // OPNA

The sound of PC-88 and PC-98.

FEATURES:
- Is stereo (FM only)
- Adds another FM block and keeps SSG block, totaling 6 FM and 3 SSG channels.
- Adds 6 Rhythm Sound Source channels with predetermined sounds (which they pulled from their drum machines): Kick, Snare, Tom, Hihat (closed), Top, Rimshot. All fixed frequency.
- Adds 1 ADPCM-B sound channel, allowing for sample playback.
- 256 kilobytes of sample memory, for sample playback

Interestingly enough, Tom and Rim are the only sounds that play at half the rate of the others, playing at 9529hz.

#### YM2610 // OPNB

An improvement of OPNA. Two FM channels, however, got lost on the way here.

FEATURES:
- RSS block is now ADPCM-A block
- ADPCM-A and ADPCM-B had separate 16-megabyte memory pools.
- Extended Channel is now 2

##### YM2610B // OPNB2

Taito asked Yamaha to bring back 2 missing FM channels, so they did in this chip.

#### YM2612 // OPN2

Well-known sound of the Genesis.
It is paired with an TI SN76489 in that console.

FEATURES:
- Is stereo
- Replaces the SSG with another block of FM channel, totaling 6.
- Channel 6 has a special DAC mode which, while enabled, disables output of channel 6 FM unit and replaces it with a direct out.
- Has a chip-level but that distorted output on low volume levels, which, paired with a built-in 9-bit DAC in the early models, degraded sound quality.

##### YM3438 // OPN2C

Revision of the chip that fixed the distortion bug, but left the 9-bit DAC.

##### YMF276 // OPN2L

Revision of the chip that made the DAC external, increasing the sound quality.

### OPL (Operator Type-L) Family

The classic sound of Sound Blasters and AdLibs

#### YM3526 // OPL

Also known as OPL1. Made as a significant cost reduction.

FEATURES:
- 9 2-operator FM channels; Since there are only 2 operators, there are now only 2 algorithms: OP1 + OP2 and OP1 -> OP2.
- Mono.
- Gets rid of Decay 2 stage, it is instead a sustain. If set, the sound will hold at sustain level, else will decay at Release Rate upon reachin the level.
- Per-operator toggles for tremolo and vibrato.
- Multipliers 11, 13, and 14 are gone. 10, 12 and 15 are used instead. Mfs couldnt even connect multipliers for those :broken_heart:
- Level scaling: will scale the operator's level depending on the key. 0 is none, 2 is little, 1 is medium and 3 is very.
- Rate scaling: scales operator's envelope speed depending on the key. Is simply a toggle
- Global LFO is in the worst state it has ever been: only sine wave, fixed rate, global "deep" toggles for vibrato and tremolo.
- Lost the operator mask
- Halved the volume range: now 0 to 63
- Drums mode to compensate for bad drum ability

#### YM3812 // OPL2

Sound of the AdLib and early Blasters.

FEATURES:
- Holy shit its stereo again
- 3 additional wave shapes: Cut Sine, Absolute Sine and Quarter Sine

#### YM2413 // OPLL

A cost-cut OPL2.

FEATURES:
- Fuck we have degraded to mono again
- Bad DAC
- Only 1 user patch at a time
- Only Sine and Cut Sine are available
- Only 1 algorithm, OP1 -> OP2
- If a channel is already sounding, OPLL *will* damp it before keying a new note on. Damping of the modulator is also delayed, and bleeds into the next note.
- Introduces patch switching. This bug allows to get new tones by quickly switching from one patch to another, which gets the envelope generator in an unintended state.

##### YMF281 // OPLL-P

Different patch set.

##### YM2423 // OPLL-X

Ditto.

##### Konami DS1001 // VRC VII

A cut-cost OPLL. Wow.

FEATURES:
- Better DAC, somehow
- Last 3 channels are disconnected from the output on the die rather than being fully gone;
- The chip is permanently in drums mode unless the test register is engaged. There is no sound due to above reasons
- Only used in like 1 game, Lagrange Point.

#### YMF262 // OPL3

Sound of later Sound Blasters.

Clocked at 4 times the are of OPL2, requiring a quartz of 14.3mhz.
Feedback is also slightly different: Yamaha averages between last 2 samples whereas CQM just uses the last sample.
FEATURES:
- Additional 4 waves: Alternate Sine, Absolute Alternate Sine, Square and Sawtooth (passed through the exponent table).
- Holy shit we are quad
- Adds pseudo-4-operator mode which pairs two channels into 1 4-op one and can be activated on first 6 pairs; which changes the algorithms to the following: Alg 1 is OP1 -> OP2 -> OP3 -> OP4, Alg 2 is OP1 + ( OP2 -> OP3 -> OP4 ), Alg 3 is ( OP1 -> OP2 ) + ( OP3 -> OP4 ), OP1 + OP4 + ( OP2 -> OP3 )
- 18 2-operator voices

##### YMF289B // OPL3-L

Low-power CMOS version of OPL3

Also requires 33.9mhz oscillator.

Also outputs at a 44.1khz rate.

#### ESS ESFM

Worth mentioning as besides beind just an OPL3 clone, it is significantly more powerful and less known.

Yamaha tried pursuing ESS with a lawsuit, but they won because they had a different feedback algorithm. It also produces unique distortions.
How does it work? Simple!

1. Operator generates a sample
2. That sample is then fed into feedback circuit
3. Feedback circuit output is fed into the input 28 more times
4. Apply the final feedback output to operator phase

Possibly even more differences are present to get around Yamaha's patents, like doing boolean fuckery
to generate sine wave instead of a lookup, same goes for exponent table.

FEATURES:
- Different feedback algorithm, producing unique distortion
- Is stereo instead of being quad
- Envelope Delay stage
- Per-operator properties: frequency, panning, Deep Vibrato and Tremolo toggles
- Fixed OP1->OP2->OP3->OP4 algorithm. Instead you have control over operator Input Levels and Mix Outputs. Input Level on OP1 is feedback.
- All 18 channels are 4-operator
- Operator 4 of each voice can have one of the 4 noise modes: None, Snare (square + noise), HiHat (pseudo-ringmod with OP3 + noise) and Top (pseudo-ringmod with OP3 + double pitch input)

Overall can be described as a step towards OPS2.

#### Creative Quadratic Modulation (CQM)

Worth mentioning as besides being just an OPL3 clone, it behaves differently.

FEATURES:
- Is stereo
- Instead of grouping 2 channels into 1 4-op one, it just disables the paired channel and enables 2 extra operators on the first channel.
- Generates sine wave by multiplying phase with itself instead of a lookup which result in a square-ish sine
- Inverted output

#### YMF278 // OPL4

A continuation to OPL line that brings sample synthesis.

FEATURES:
- Technically hexa-channel. One stereo pair for FM+PCM mix and 2 stereo pairs for separate FM and PCM output for connection to external DSP
- 24 channels of PCM derived from MultiPCM, with addition of Damp and Pseudo-reverb, and usually paired with TG100's 2 megabyte GM set on YRW801 ROM, meeting the reqirements to be called a GM device. Can address up to 4 megabytes of samples.
- 8 levels of volume control to set master level of FM and PCM for balancing purposes, bor both channels. Default setting is 4/4 for FM and 7/7 for PCM.

Also requires 33.9mhz quartz.

### Y8950

Has no name besides this one.

Is OPL but with additional ADPCM channel.

### Yamaha MA series

Designed for and used in mobile devices. Least documented of all chips.

### YMU757 // MA-1

Mobile Audio 1.

This chip is inferior even to VRC7, which by itself is a stripped version of a stripped version.
Pathetic

FEATURES:
- 4!!!! 2-operator FM voices
- 2 selectable operator waveforms: sine and half-sine
- Reduced frequency range: 
  - 4 block settings (0..3, manual advises not to use 0)
  - 16 keycode settings (12 usable)

...effectively limiting the effective frequency range to C#3 (~139hz)..C-6 (~1046hz) with multiplier 1. Wider range can be generated at the cost of making certain combinations of multipliers impossible.

- Reduced multiplier range: 0..7 instead of 0..15
- Global pitch LFO: ~6.4hz, +-13.47 cents deep; each channel has LFO enable bit
- 16 attack rate, decay rate, release rate and sustain level settings; only 14 rates are usable
- 64 TL levels
- EGS bit: sets release rate to 6 on release
- 8 feedback levels; interestingly enough applied onto carrier instead of the modulator
- Is mono

### YMU759 // MA-2

A jump from a pathetic 4-voice FM synth to a proper 16-voice FM synthesizer.

This one is basically OPL3 with slight changes and additions here and there

FEATURES:
- 32 operators
- 2 modes: 2-op and 4-op
- Exposes FM registers, allowing direct control of sound
- 1 ADPCM channel with 4 or 8 khz playback rate
- 8 waveforms shared with OPL3
- 4 LFO speeds
- 4 vibrato and tremolo depths
- 6 algorithms (TODO: what are they?)

---

TODO: rest of MA series