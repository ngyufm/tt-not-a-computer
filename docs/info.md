<!--- This file is used to generate your project datasheet. Please fill in the information below and delete any unused sections. You can also include images in this folder and reference them in the markdown. Each image must be less than 512 kb in size, and the combined size of all images must be less than 1 MB. -->
## How it works
 
This is the brain of a 4-bit **relay computer**: a very loud machine built from about 100 relays, whose two outputs hit drums. The adder, OR gates, zero detector and 8-line multiplexer are copied gate for gate from the relay schematic (one relay = one logic gate). The motors, program reel and RAM tape reel stay outside the chip.
 
It is a "move" computer: every instruction copies one **source** into one **destination**, on the rising edge of `clk`.
 
**Sources** (`ui_in[2:0]`):
 
| Code | Source | Value |
|------|--------|-------|
| 0 | SUM | A + B (4 bits, carry goes to the flag) |
| 1 | AND | A and B |
| 2 | XOR | A xor B |
| 3 | OR | A or B |
| 4 | STATUS | bit 0 = carry of A + B, bit 1 = (A == 0), bit 2 = 0, bit 3 = checkpoint input |
| 5 | TAPE | the 4 tape-read inputs |
| 6 | A | register A |
| 7 | B | register B |
 
**Destinations** (`ui_in[3]` = select 1, `ui_in[4]` = select 2):
 
| ui_in[3] | ui_in[4] | Destination |
|----------|----------|-------------|
| 0 | 0 | A |
| 1 | 0 | PORT (the output register, drives `uo_out[3:0]`) |
| 0 | 1 | B (also the data written to the tape, on `uio[5:2]`) |
| 1 | 1 | SPECIAL |
 
A value sent to **SPECIAL** appears on `uo_out[7:4]` for one clock. Bit 0 means move the tape Right, bit 1 Left, bit 2 write B onto the tape, and bit 3 Reverse (rewind the program reel to the last checkpoint). The program reel and tape reel are outside the chip: a microcontroller, or a person, watches these outputs and acts like the reels.
 
`rst_n` low clears A, B, PORT and SPECIAL to 0.
 
There are no constants in the instruction set, so numbers are built from the flags. With A = 0, STATUS gives 2. A carry gives 1. Then adding builds everything else.
 
## How to test
 
Set `ui_in`, then give one clock pulse. Each pulse runs one instruction. On the demo board, use the input switches, the clock button and the 7-segment display: segments a–d show PORT, and e, f, g and the dot show Right, Left, WE and Reverse.
 
Reset first, then run this sequence. Leave `uio[1:0]` at 0 except in step 12.
 
| Step | Instruction | ui_in | Expected uo_out | Also check |
|------|-------------|-------|-----------------|------------|
| 1 | STATUS → B | 0x14 | 0x00 | uio[3] = 1 (B = 2) |
| 2 | B → A | 0x07 | 0x00 | uio[7] = 0 (A is no longer 0) |
| 3 | SUM → PORT | 0x08 | 0x04 | 2 + 2 = 4 |
| 4 | SUM → A | 0x00 | 0x04 | A = 4 |
| 5 | SUM → B | 0x10 | 0x04 | uio[5:2] = 6 |
| 6 | SUM → A | 0x00 | 0x04 | uio[6] = 1 (A = 10, and 10 + 6 carries) |
| 7 | XOR → PORT | 0x0A | 0x0C | 10 xor 6 = 12 |
| 8 | AND → PORT | 0x09 | 0x02 | 10 and 6 = 2 |
| 9 | OR → PORT | 0x0B | 0x0E | 10 or 6 = 14 |
| 10 | SUM → PORT | 0x08 | 0x00 | 16 wraps to 0 |
| 11 | STATUS → PORT | 0x2C | 0x09 | carry + checkpoint |
| 12 | TAPE → PORT | 0x4D, uio[0] = 1 | 0x05 | tape value 5 |
| 13 | A → SPECIAL | 0x1E | 0xA5 | Left + Reverse pulse |
| 14 | B → SPECIAL | 0x1F | 0x65 | Left + write pulse |
| 15 | B → PORT | 0x0F | 0x06 | SPECIAL clears after one clock |
 
## External hardware
 
None needed for the test above: the demo board's input switches, clock button and 7-segment display are enough.
 
To run real programs, the demo board's microcontroller (or any microcontroller) can play the program reel and the RAM tape reel. Each clock, it sets `ui_in` from the program, reads `uo_out[7:4]` to move or rewind, and stores `uio[5:2]` on its tape when the write bit is set. The full relay computer drives its drums from PORT bits 0 and 1.

None needed for the test above: the demo board's input switches, clock button and 7-segment display are enough.

To run real programs, the demo board's microcontroller (or any microcontroller) can play the program reel and the RAM tape reel. Each clock, it sets ui_in from the program, reads uo_out[7:4] to move or rewind, and stores uio[5:2] on its tape when the write bit is set. The full relay computer drives its drums from PORT bits 0 and 1.
