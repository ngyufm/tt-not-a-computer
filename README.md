![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/fpga/badge.svg)

# Not a computer

The 4-bit brain of a very loud, drum-hitting relay computer, on a Tiny Tapeout chip (GF180, 1x1 tile).

The relay computer was designed in KiCad first: about 100 relays, a punched program reel, a RAM tape reel with flaps, and two motor outputs that hit drums. Its logic (adder, OR gates, zero and equal detectors, 8-line multiplexer, destination decoder) is copied gate for gate into this chip, one relay to one logic gate. The registers are flip-flops. The reels and motors stay outside the chip.

- [Datasheet: how it works and how to test](docs/info.md)
- [Wokwi project](https://wokwi.com/projects/482555612078575617)

## In one minute

Every instruction moves one **source** into one **destination** on the rising edge of `clk`.

| Sources (`ui_in[2:0]`) | Destinations (`ui_in[3]`, `ui_in[4]`) |
|---|---|
| SUM, AND, XOR, OR of A and B | A (0, 0) |
| STATUS: carry, checkpoint hole, A = B, A ≠ 0 | PORT (1, 0): the drums |
| TAPE (`uio[3:0]`) | B (0, 1): also the tape write data |
| A, B | SPECIAL (1, 1): tape Right / Left / write, and Reverse |

Loops work like Brainf*ck's `]`: with B = 0, sending STATUS to SPECIAL rewinds the program reel to the last checkpoint while A ≠ 0.

## Pins

| Pins | Use |
|---|---|
| `ui_in[2:0]` | source select |
| `ui_in[4:3]` | destination select |
| `ui_in[5]` | checkpoint hole from the program reel |
| `ui_in[7:6]` | unused |
| `uo_out[3:0]` | PORT (bits 0 and 1 drive the two drums) |
| `uo_out[7:4]` | SPECIAL pulse: Right, Left, write, Reverse |
| `uio[3:0]` | tape read (inputs) |
| `uio[7:4]` | B, the value written to the tape (outputs) |

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that makes it easier and cheaper than ever to get digital and analog designs manufactured on a real chip. Learn more at https://tinytapeout.com.
