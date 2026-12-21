# What is ECW?

ECW is a bank format used by Ensoniq/Creative Software Synthesizer.

As I found basically no tools nor even an unofficial doc for the format,
I made my own, with the help of Claude. If you hate AI, get over it.

This doc is based on the one I found on the internet, which was not really easy to do.

I will edit this as I play around with it, especially since there is
a [PoC](https://github.com/djtuBIG-MaliceX/ECWSynth_PoC) that ports
the synth to modern windows versions. And that allows me to fuck around and find out.

## The software synth

The software synthesizer is a 128-voice GM/GS synth
that lacks filters and has toggleable global reverb
and chorus. It consumes the aforementioned ECW banks
to produce sound output.

# Bank format

| offset | type       | description                                                                        |
| :----- | :--------- | :--------------------------------------------------------------------------------- |
| 0x0000 | char[4]    | Signature. Always `ECLW`                                                           |
| 0x0004 | u32        | Padding                                                                            |
| 0x0008 | u32        | Absolute offset to data; `0x700` in all 3 default banks. `DT_OFS` |
| 0x000C | u32        | Unknown. Always `0x10`                                                             |
| 0x0010 | char[80]   | Copyright information string.                                                      |
| 0x0060 | char[80]   | Wavetable set name.                                                                |
| 0x00B0 | char[256]  | Original filename.                                                                 |
| 0x01B0 | char[80]   | Description.                                                                       |
| 0x0200 | char[1280] | Info. Only 963 characters are usable, synth refuses to load banks with the rest not being nulls. The length assumes the data starts at `0x700` |
| ---    | ---        | --- |
| 0x0700 | u32        | Padding	|
| 0x0704 | u32        |	Absolute offset to bank map.                                `BANK_OFS`	|																	   
| 0x0708 | u32        |	Bank map length, bytes; `0x100` in all 3 default banks.     `BANK_LEN` |																			   
| 0x070C | u32        |	Bank map amount; `0x1` in all 3 default banks.              `BANK_CNT` |																			   
| 0x0710 | u32        |	Absolute offset to drum kit map.                            `DRUM_OFS` |																			   
| 0x0714 | u32        |	Drum kit map length; `0x100` in all 3 default banks.        `DRUM_LEN` |																			   
| 0x0718 | u32        |	Drum kit map amount; `0x1` in all 3 default banks.          `DRUM_CNT` |																			   
| 0x071C | u32        |	Absolute offset to MIDI patch maps.                        `PATCH_OFS` |																	   
| 0x0720 | u32        |	MIDI patch maps length; length is count of maps times 256. `PATCH_LEN` |																	   
| 0x0724 | u32        |	MIDI patch map count.                                      `PATCH_CNT` |																	   
| 0x0728 | u32        |	Absolute offset to drum note maps.                         `DNOTE_OFS` |																	   
| 0x072C | u32        |	Drum note maps length; length is count of maps times 256.  `DNOTE_LEN` |																	   
| 0x0730 | u32        |	Drum note maps cound.                                      `DNOTE_CNT` |																	   
| 0x0734 | u32        |	Absolute offset to inst headers.                            `INST_OFS` |																	   
| 0x0738 | u32        |	Inst headers length; length is count of headers times 23.   `INST_LEN` |																	   
| 0x073C | u32        |	Inst headers amount.                                        `INST_CNT` |
| 0x0740 | u32        |	Absolute offset to patch headers.                          `PHEAD_OFS` |																	   
| 0x0744 | u32        |	Patch headers length; length is count of headers times 76. `PHEAD_LEN` |																	   
| 0x0748 | u32        |	Patch headers amount.                                      `PHEAD_CNT` |																	   
| 0x074C | u32        | Padding	|
| 0x0750 | u32        | Absolute offset to array 1.                                     `ARR1_OFS` |
| 0x0754 | u32        | Length of array 1; length is amount of entries times 2.         `ARR1_LEN` |
| 0x0758 | u32        | Amount of entries in array 1.                                   `ARR1_CNT` |
| 0x075C | u32        | Absolute offset to array 2.                                     `ARR2_OFS` |
| 0x0760 | u32        | Length of array 2; length is amount of entries times 2.         `ARR2_LEN` |
| 0x0764 | u32        | Amount of entries in array 2.                                   `ARR2_CNT` |
| 0x0768 | u32        | Absolute offset to array 3.                                     `ARR3_OFS` |
| 0x076C | u32        | Length of array 3; length is amount of entries times 2.         `ARR3_LEN` |
| 0x0770 | u32        | Amount of entries in array 3.                                   `ARR3_CNT` |
| 0x0774 | u32        | Absolute offset to sample headers.                              `SMPL_OFS` |
| 0x0778 | u32        | Length of sample headers; length is amount of headers times 16. `SMPL_LEN` |
| 0x077C | u32        | Amount of sample headers.                                       `SMPL_CNT` |
| 0x0780 | u32        | Padding	|
| 0x0784 | u32        | Absolute offset to sample data.                                 `WAVE_OFS` |
| 0x0788 | u32        | Length of sample data.                                          `WAVE_LEN` |

# Headers

## Sample header

16 bytes long.

| offset | type       | description                                                                        |
| :----- | :--------- | :--------------------------------------------------------------------------------- |
| 0x00   | u8         | High key   |
| 0x01   | u8         | Flag field. Sample loops is this is set to either value in [2, 3, 128, 144, 146, 148, 227] |
| 0x02   | s8         | Fine tune; 1/256th of a semitone |
| 0x03   | s8         | Coarse tune; semitone |
| 0x04   | u32        | Sample start offset; mesaured in 1/8th |
| 0x08   | u32        | Sample loop start offset; mesaured in 1/8th |
| 0x0C   | u32        | Sample loop end offset; mesaured in 1/8th |

## Patch header

76 bytes long.

| offset | type       | description                                                                        |
| :----- | :--------- | :--------------------------------------------------------------------------------- |
| 0x00   | s8         | Pitch envelope strength; inverts on negative values |
| 0x01   | u8         | CC#001 Mod wheel sensetivity |
| 0x02   | u8         | Scale type. 0 = 12-tone, 1 = fixed, 2 = 24-tone |
| 0x03   | u64        | ??? |
| 0x0B   | u16        | Entry assigned to this patch in array 1 |
| 0x0D   | u8         | Fine tune??? |
| 0x0E   | u16        | ??? |
| 0x10   | u?8        | Split point shift |
| 0x11   | char[10]   | ??? |
| ---    | ---        | Pitch envelope (what units?) |
| 0x1B   | u?8        | Pitch envelope release level? |
| 0x1C   | u8         | Pitch envelope initial level |
| 0x1D   | u8         | Pitch envelope delay |
| 0x1E   | u8         | Pitch envelope attack time |
| 0x1F   | u8         | Pitch envelope attack level |
| 0x20   | u8         | Pitch envelope decay 1 time |
| 0x21   | u8         | Pitch envelope decay 1 level |
| 0x22   | u8         | Pitch envelope decay 2 time |
| 0x23   | u8         | Pitch envelope decay 2 level |
| 0x24   | u8         | Pitch envelope release time |
| 0x25   | u8         | Pitch envelope velocity sensetivity |
| 0x26   | u8         | ??? |
| 0x27   | u8         | Pitch envelope key sensetivity |
| 0x28   | u8         | Pitch envelope flags; 1 = ignore key-off |
| 0x29   | char[16]   | ??? |
| ---    | ---        | Volume envelope |
| 0x39   | u8         | Volume envelope release level? |
| 0x3A   | u8         | ??? |
| 0x3B   | u8         | Volume envelope initial level |
| 0x3C   | u8         | Volume envelope attack time |
| 0x3D   | u8         | Volume envelope attack level |
| 0x3E   | u8         | Volume envelope decay 1 time |
| 0x3F   | u8         | Volume envelope decay 1 level |
| 0x40   | u8         | Volume envelope decay 2 time |
| 0x41   | u8         | Volume envelope decay 2 level |
| 0x42   | u8         | Volume envelope release time |
| 0x43   | u8         | Volume envelope velocity sensetivity |
| 0x44   | u8         | ??? |
| 0x45   | u8         | Volume envelope key sensetivity |
| 0x46   | u8         | Volume envelope flags; 1 = ignore key-off |
| 0x47   | u8         | ??? |
| ---    | ---        | Vibrato (what units?) |
| 0x48   | u8         | Vibrato depth; applied on top of modulation |
| 0x49   | u8         | Vibrato speed |
| 0x4A   | u8         | Vibrato delay |
| 0x4B   | u8         | ??? |

## Instrument header

23 bytes long. Structure depends on the structure flag.

### Variant 1

| offset | type       | description                                                                        |
| :----- | :--------- | :--------------------------------------------------------------------------------- |
| 0x00   | u8         | Structure flag; 0 for this type. |
| 0x01   | u8         | Tone activate flag. 0 = only tone 1, 1 = both tones, 2 or 3 = only tone 2, else none |
| 0x02   | u8         | Tone split key, if tone activate flag is 0 |
| ---    | ---        | Tone 1 |
| 0x03   | u16        | Patch used for this tone |
| 0x05   | s8         | Volume envelope depth |
| 0x06   | s8         | Pan |
| 0x07   | s8         | Coarse tune |
| 0x08   | s8         | Fine tune; 1/256th of a semitone |
| 0x09   | u16        | ms delay before tone starts after a key-on |
| 0x0B   | u8         | Flags |
| 0x0C   | u8         | Exclusive group |
| ---    | ---        | Tone 2 |
| 0x0D   | u16        | Patch used for this tone |
| 0x0F   | s8         | Volume envelope depth |
| 0x10   | s8         | Pan |
| 0x11   | s8         | Coarse tune |
| 0x12   | s8         | Fine tune; 1/256th of a semitone |
| 0x13   | u16        | ms delay before tone starts after a key-on |
| 0x15   | u8         | Flags |
| 0x16   | u8         | Exclusive group..? |

### Variant 2

| offset | type       | description                                                                        |
| :----- | :--------- | :--------------------------------------------------------------------------------- |
| 0x00   | u8         | Structure flag; 255 for this type. |
| 0x01   | u8         | ??? |
| 0x02   | u16        | Tone 1 patch |
| 0x04   | u8         | Tone 1 high key |
| 0x05   | u16        | Tone 2 patch |
| 0x07   | u8         | Tone 2 high key |
| 0x08   | u16        | Tone 3 patch |
| 0x0A   | u8         | Tone 3 high key |
| 0x0B   | u16        | Tone 4 patch |
| 0x0D   | u8         | Tone 4 high key |
| 0x0E   | u16        | Tone 5 patch |
| 0x10   | u8         | Tone 5 high key |
| 0x11   | u16        | Tone 6 patch |
| 0x13   | u8         | Tone 6 high key; always 127 |

---

## Arrays

All array entries are of type `unsigned short` (aka `uint16_t`)

### Array #3

Each entry of this array is assigned a sample header ID.

### Array #2

Each entry of this array is assigned an entry ID from array #3

### Array #1

Each entry of this array is assigned an entry ID from array #2

## Maps

All array entries are of type `unsigned short` (aka `uint16_t`)

If there are multiple maps, they are squential.

### Drum note map

This is simply an array that maps instruments to one of 128 MIDI notes.

Each entry of this array is assigned an instrument ID.

### Drum kit map

This is simply an array that maps drum note maps to drum kits.

Each entry of this array is assigned a drum note map ID.

### Patch map

This is simply an array that maps instruments to Program Changes.

Each entry of this array is assigned an instrument ID.

### Bank map

This is simply an array that maps patch maps to MIDI banks

Each entry of this array is assigned a patch map ID.

---

TODO: what do arrays do?