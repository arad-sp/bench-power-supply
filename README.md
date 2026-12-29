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
| Dec 21, 2026 | Soldered the rest of the resistors (33, 82, 220, 3K9, 4K7, 1K5, 270K, 2× 56K, 2K2, 2K2/1W, 0.47 Ω/5 W). **All 22 resistors done.** Lost the 56Ks, so drove to Sayal Electronics and bought replacements plus heatsink parts for the power transistor. |
| Dec 22, 2026 | Soldered the diodes (4× 1N5408 bridge, 1N4004, 4× 1N4148, 2× 5V1 zeners), small capacitors, 9014/9015 transistors, 2× 47 µF and 10 µF electrolytics, 100K trimmer position, fan header, both knob connectors, and the AC-in and output terminals. Redid one rough joint. Beep-tested the capacitor legs and fan pins: no shorts. Found that the trimmer marked 103 (10K) is in a spot the board labels 100K; still to resolve. |
| Dec 23, 2026 | **All board parts soldered.** Added 3 chip sockets, the LED, the 7824 regulator, the D882 with its small heatsink, the 3300 µF main capacitor, and the D1047 power transistor on a large heatsink. The D1047 is insulated with thermal tape and a nylon washer, and the meter showed no connection from its middle leg to the screw or the heatsink. Bought a 100K trimmer, a 2 A slow-blow fuse and holder, and a 10 Ω / 15 W test load. Not powered yet. |
| Dec 25, 2026 | **Wired and ready for first power-up.** Soldered the voltage and current knobs to their cables and checked that each one goes from 0 to about 10K. Wired the 24 V AC adapter to the board through a 2 A slow-blow fuse. Beep tests before power: no short on the AC input or the output, the fuse is good, and both supply wires connect end to end. The three op-amp chips are still out until the voltages are checked. Not powered yet. |
| Dec 26, 2026 | **First power-up: no smoke, and both supply voltages are right.** Tested with the three op-amp chips out. The total across two of the chips would be 42.1 V, which is too much for the TL081CP, so they stay out until the supply voltage is lowered. |
| Dec 29, 2026 | **Board matches the schematic.** With the adapter unplugged and the chips out, I checked the real board against my KiCad schematic with the meter. Every check passed (table below). Next: swap the 24 V AC adapter for a 16.5 V AC one, measure the supply again, then fit the chips. |

## Test
**First power-up, op-amp chips out (Dec 26)**

| What I measured | Expected | Measured |
|---|---|---|
| Main DC voltage | 33 to 38 V | **36.9 V** |
| Negative supply | about -5.1 V | **-5.24 V** |
| Total across the two op-amps that use both | 36 V or less | **42.1 V (too high)** |

The TL081CP datasheet (TI SLOS081, rev. O) recommends 40 V at most and lists 42 V as the absolute maximum, and another section of it says 36 V. Planned fix: a 16.5 V AC adapter, which should bring the total to about 30 V. The trade-off is a lower maximum output, about 16 to 18 V (estimated, not measured yet).

**Board against schematic, adapter unplugged, op-amp chips out (Dec 29)**

| What I checked | Expected | Result |
|---|---|---|
| Pin 7 of all three chip sockets to the main capacitor's plus | Beep | Beep |
| Pin 4 of U2 to pin 4 of U3 | Beep | Beep |
| Pin 4 of U1 to the output minus | Beep | Beep |
| U2 pins 1 and 5 to the two ends of the trimmer | Beep | Beep, both |
| Trimmer's middle leg to the output minus | About 270 kΩ | 0.26 MΩ |
| D1047 middle leg to its mounting screw | No beep | No beep |
| AC input, middle terminal to an outer one | No beep | No beep |
| D882 middle leg to the main capacitor's plus | Beep | Beep |
| D882 emitter to the D1047's base | Beep | Beep |
| Voltage knob connector | One end goes to the output minus | Found it |
| Current knob connector to the output minus | About 33 Ω at one end | 33.6 Ω, other end open |
| 0.47 Ω current-sense resistor, by difference | About 0.5 Ω | 33.6 − 33.0 = 0.6 Ω |

_Coming: output voltage range, voltage under load, current-limit accuracy, ripple._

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
- Four diodes in a bridge turn AC into bumpy DC. The large capacitor then fills the dips, and a bigger load makes the dips deeper.
- A zener diode holds a steady voltage, like the overflow drain on a sink.
- Electrolytic capacitors have a direction: the stripe marks the negative leg. Fitted backwards, they can burst.
- Three-digit codes give two digits plus the number of zeros: 104 on a capacitor is 100,000 pF (0.1 µF), and 103 on a trimmer is 10,000 Ω (10K). Check the code before soldering.

**Soldering**
- Heat the leg and the pad together for about 2 seconds, then feed solder to the joint, not the iron. Solder away first, then iron away.
- A good joint is a small, shiny cone. A dull lump means not enough heat; a big ball means too much solder.
- Keep the tip clean (brass wool) and tinned. Trim legs after soldering and brush off loose solder balls so nothing bridges two pads.
- Solder showing through on the top side means the hole filled completely. That is good.

**Heat and mechanics**
- The power transistor's metal back is electrically live. It mounts on a heatsink through an insulating pad, with a nylon shoulder washer so the screw can't touch it either.
- Heatsinks are rated in °C/W: lower is better. Bigger fins cool more.
- Screw sizes matter: 4-40 ≈ M3, while 6-32 is too thick and 2-56 too thin. Screw and nut must be the same thread.
- The only thing between the transistor and the heatsink should be the thermal tape. I first put the washer there, which would have left an air gap that traps heat. The washer goes under the screw head.
- Peel the backing off both sides of thermal tape. I missed this the first time and had to redo it.
- The large heatsink's fins sat too close to nearby parts, so I raised it until there was a clear gap.
- Check direction before soldering. My 7824 was in backwards at first, and a photo check caught it in time.
- Why the D1047 needs insulating tape and a shoulder washer but the D882 doesn't: the D1047's live metal back is bolted to a large heatsink that could short the circuit. The D882 sits on its own small, isolated heatsink that doesn't touch anything else.

**Wiring and fuses**
- A fuse is a thin wire that melts if too much current flows. It sits in series with one supply wire, so with the fuse out, that path is open. My 24 V wire didn't beep until I put the fuse in.
- A slow-blow fuse allows the short rush of current when the large capacitor first charges, but still blows if the overload lasts.
- Hook stranded wire clockwise around a screw, the same way the screw turns, so tightening pulls it in. Twist it tight and keep the bare end short. My first try frayed badly and I redid it.
- Don't put solder on wire ends that go under a screw. Bare copper grips better.
- Only strip what fits inside the terminal block. Bare wire sticking out can touch its neighbour.
- Test the board for shorts before connecting the adapter. Once it's connected, the meter can beep through the adapter and hide a real short.
- A knob here is a 10K variable resistor. The middle leg slides between the two ends, so I used the meter to find which end reads 0 when turned fully left.

**First power-up**
- Power up with the chips out first and measure the voltages. It showed a problem that could have destroyed them.
- A 24 V AC adapter doesn't give 24 V DC. The capacitor charges to the peak of the AC, so I measured 36.9 V.
- The large capacitor stays charged after the power is off. Wait until the meter reads below 1 V before touching the board.
- Alligator clips are too big for small parts. One touched the wrong leg and I read 0.55 V instead of 5 V. The bare probe tips gave -5.24 V.

**Checking a board against its schematic**
- From the back of the board, everything is mirrored. I first touched pin 6 instead of pin 7 because I counted from the front view.
- The square pad marks pin 1 of a chip socket.
- Very small resistances are hard to read directly: 0.47 Ω showed as 0.1 to 0.3 Ω with a low meter battery. Measuring a 33 Ω path with and without that resistor in it, then subtracting, gave a much better answer.
- Check every part's limits against the real supply voltage before buying. That would have caught the 24 V adapter problem early.

## Photos
| First joints (Dec 19) | Board after day 2 (Dec 21) | All 22 resistors (Dec 21) | Diodes, capacitors, connectors (Dec 22) | All parts soldered (Dec 23) | Wired, not powered yet (Dec 25) | First power-up (Dec 26) |
|---|---|---|---|---|---|---|
| ![First solder joints](photos/2026-12-19-first-joints.jpg) | ![Board front](photos/2026-12-21-board-front.jpg) | ![All resistors](photos/2026-12-21-all-resistors.jpg) | ![Board after Dec 22](photos/2026-12-22-board-front.jpg) | ![All parts soldered](photos/2026-12-23-board-complete.jpg) | ![Adapter, fuse and board wired](photos/2026-12-25-wired-not-powered.jpg) | ![First power-up](photos/2026-12-26-first-power-up.jpg) |
