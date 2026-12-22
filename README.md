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
|---|---|---|
| Dec 19, 2026 | Sorted resistors with a multimeter. Soldered my first joints: 5× 10K, 2× 1K, 2× 27K, 1× 2K2. Checked each with the meter. |
| Dec 21, 2026 | Soldered the rest of the resistors (33, 82, 220, 3K9, 4K7, 1K5, 270K, 2× 56K, 2K2, 2K2/1W, 0.47 Ω/5 W). **All 22 resistors done.** Lost the 56Ks, so drove to Sayal Electronics and bought replacements plus heatsink parts for the power transistor. |

## Test
_Coming: no-load voltage range, voltage under load, current-limit accuracy, ripple._

## Results
_Coming._

## What I learned
**Measuring**
- A multimeter only works with the leads pushed fully in. "0.L" means an open circuit: nothing connected, or a value above the range.
- The range sets the units: on 20k, a reading of 0.98 means 980 Ω, so about a 1K resistor. Pick the smallest range that still fits the value.
- Real parts are never exact. A 1K reading 980 Ω is 2% low and still in spec.
- Measure every part before it goes in, and trust the board's printed labels.

**Parts**
- Color bands give a resistor's value. Blue metal-film resistors are 1% accurate; tan carbon-film ones are 5%, and both are fine here.
- Resistors also have a power rating. The 2K2 that drains the main capacitor carries about 0.5 W (P = V²/R ≈ 33²/2200), so it needs the thick 1 W part, not a 1/4 W one.
- Parts that get hot (the 0.47 Ω / 5 W current-sense resistor) sit raised off the board so air can cool them.
- Small glass parts with a black band are diodes, not resistors. They only work one way round, and a meter's Ω reading on them means nothing.

**Soldering**
- Heat the leg and the pad together for about 2 seconds, then feed solder to the joint, not the iron. Solder away first, then iron away.
- A good joint is a small, shiny cone. A dull lump means not enough heat; a big ball means too much solder.
- Keep the tip clean (brass wool) and tinned. Trim legs after soldering and brush off loose solder balls so nothing bridges two pads.
- Solder showing through on the top side means the hole filled completely. That is good.

**Heat and mechanics**
- The power transistor's metal back is electrically live. It mounts on a heatsink through an insulating pad, with a nylon shoulder washer so the screw can't touch it either.
- Heatsinks are rated in °C/W: lower is better. Bigger fins cool more.
- Screw sizes matter: 4-40 ≈ M3, while 6-32 is too thick and 2-56 too thin. Screw and nut must be the same thread.

## Photos
| First joints (Dec 19) | Board after day 2 (Dec 21) | All 22 resistors (Dec 21) |
|---|---|---|
| ![First solder joints](photos/2026-12-19-first-joints.jpg) | ![Board front](photos/2026-12-21-board-front.jpg) | ![All resistors](photos/2026-12-21-all-resistors.jpg) |
