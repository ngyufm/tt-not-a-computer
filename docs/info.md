<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This is the brain of a 4-bit **relay computer**: a very loud machine built from about 100 relays, whose two outputs hit drums. The adder, OR gates, zero/equal detectors and 8-line multiplexer are copied gate for gate from the relay schematic (one relay = one logic gate). The motors, program reel and RAM tape reel stay outside the chip.

It is a "move" computer: every instruction copies one **source** into one **destination**, on the rising edge of `clk`.

**Sources** (`ui_in[2:0]`):

| Code | Source | Value |
|------|--------|-------|
| 0 | SUM | A + B (4 bits; the carry is a flag) |
| 1 | AND | A and B |
| 2 | XOR | A xor B |
| 3 | OR | A or B |
| 4 | STATUS | bit 0 = carry of A + B, bit 1 = checkpoint hole (`ui_in[5]`), bit 2 = (A == B), bit 3 = (A != 0) |
| 5 | TAPE | the 4 tape-read inputs, `uio[3:0]` |
| 6 | A | register A |
| 7 | B | register B |

**Destinations** (`ui_in[3]` = select 1, `ui_in[4]` = select 2):

| ui_in[3] | ui_in[4] | Destination |
|----------|----------|-------------|
| 0 | 0 | A |
| 1 | 0 | PORT (the output register, drives `uo_out[3:0]`) |
| 0 | 1 | B (also the data written to the tape, on `uio[7:4]`) |
| 1 | 1 | SPECIAL |

A value sent to **SPECIAL** appears on `uo_out[7:4]` for one clock. Bit 0 means move the tape Right, bit 1 Left, bit 2 write B onto the tape, and bit 3 Reverse (rewind the program reel to the last checkpoint). The program reel and tape reel are outside the chip: a microcontroller, or a person, watches these outputs and acts like the reels.

`rst_n` low clears A, B, PORT and SPECIAL to 0.

There is no "load number" instruction. Numbers come from the tape, which works as both memory and input. Small ones also come from STATUS, which adds 1 for a carry, 2 for the checkpoint hole, 4 for A = B and 8 for A != 0.

Loops work like Brainf*ck's `]`: with B = 0, sending STATUS to SPECIAL sets the Reverse bit exactly when A != 0, so the program reel rewinds to the last checkpoint until A reaches 0. When A reaches 0, A = B also sets the write bit, which stores B (0) on the tape.

## How to test

Set `ui_in`, then give one clock pulse. Each pulse runs one instruction. On the demo board, use the input switches, the clock button and the 7-segment display: segments a–d show PORT, and e, f, g and the dot show Right, Left, WE and Reverse.

Reset first, then run this sequence. Leave the tape inputs `uio[3:0]` at 0 except in step 11.

| Step | Instruction | ui_in | Expected uo_out | Also check |
|------|-------------|-------|-----------------|------------|
| 1 | STATUS → B | 0x14 | 0x00 | uio[7:4] = 4 (A = B) |
| 2 | STATUS → A, checkpoint | 0x24 | 0x00 | A = 2 |
| 3 | SUM → PORT | 0x08 | 0x06 | 2 + 4 = 6 |
| 4 | STATUS → B | 0x14 | 0x06 | uio[7:4] = 8 (A != 0) |
| 5 | SUM → A | 0x00 | 0x06 | A = 10 |
| 6 | SUM → PORT | 0x08 | 0x02 | 10 + 8 = 18, wraps to 2 |
| 7 | STATUS → PORT | 0x0C | 0x09 | carry + (A != 0) |
| 8 | XOR → PORT | 0x0A | 0x02 | 10 xor 8 = 2 |
| 9 | AND → PORT | 0x09 | 0x08 | 10 and 8 = 8 |
| 10 | OR → PORT | 0x0B | 0x0A | 10 or 8 = 10 |
| 11 | TAPE → PORT | 0x0D, uio[3:0] = 5 | 0x05 | tape value 5 |
| 12 | A → SPECIAL | 0x1E | 0xA5 | Left + Reverse pulse |
| 13 | B → SPECIAL | 0x1F | 0x85 | Reverse pulse |
| 14 | B → PORT | 0x0F | 0x08 | SPECIAL clears after one clock |

## External hardware

None needed for the test above: the demo board's input switches, clock button and 7-segment display are enough.

To run real programs, the demo board's microcontroller (or any microcontroller) can play the program reel and the RAM tape reel. Each clock, it sets `ui_in` from the program, reads `uo_out[7:4]` to move or rewind, and stores `uio[7:4]` on its tape when the write bit is set. The whole tape port (read on `uio[3:0]`, write data on `uio[7:4]`) sits on the bidirectional header, so a tape mechanism can plug into that one connector. The full relay computer drives its drums from PORT bits 0 and 1.
