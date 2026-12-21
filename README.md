# 0–30 V / 3 A Linear Bench Power Supply (Kit Build)

My first hardware project: a linear bench power supply soldered from a through-hole kit, then tested and measured.

## Problem
I need an adjustable, current-limited power source to test my own circuits safely.

## Design
- Input: 24 V AC wall adapter (sealed; I never wire to mains)
- Output: 0–30 V DC adjustable, 2 mA–3 A current limit
- Parts: 3× TL081 op-amps, D1047 power transistor, 0.47 Ω/5 W current-sense resistor

## Build log
| Date | What I did |
|---|---|
| Dec 19, 2026 | Sorted resistors with a multimeter. Soldered my first joints: 5× 10K, 2× 1K, 2× 27K, 1× 2K2. Checked each with the meter. |
| Dec 21, 2026 | Soldered 33, 82, 220, 3K9, 4K7, 1K5, 270K and the 2K2/1W. |

## Test
_Coming: no-load voltage range, voltage under load, current-limit accuracy, ripple._

## Results
_Coming._

## What I learned
- Heat the leg and the pad together, then add solder. A small shiny cone is the goal.
- Measure every part before it goes in. The board's printed labels are the final word.

## Photos
| First joints (Dec 19) | Board after day 2 (Dec 21) |
|---|---|
| ![First solder joints](photos/2026-12-19-first-joints.jpg) | ![Board front](photos/2026-12-21-board-front.jpg) |
