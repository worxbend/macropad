# Ordering the board

How to order the board with the files in `pcb/fab/`. The main walk-through is PCBWay: 5 boards,
2 of them with turnkey assembly of every part on both faces. You solder only the nice!view. JLCPCB is
the alternative at the end.

**Nobody has placed this order yet.** The steps follow the files in this repository and PCBWay's
assembly quote form and file requirements as read on 2026-12-06. Menu names on their site may differ.
The first order is a prototype run: order the smallest quantity.

Why assembled: the 0.4 mm pitch QFN-60 and the side-emitting LEDs are poor parts to solder by hand,
and the encoders must sit flat and square for the knobs to clear the case. Three bare boards are
spares, and a board to measure on.

Read [Before you order](../README.md#before-you-order) first. Parts and stock: [parts.md](parts.md).
The whole prototype plan: [prototype.md](prototype.md).

## Ready to order?

Checked on 2026-12-07:

1. The files: `make pcb-check` reports 0 violations, 0 unconnected items and 0 schematic parity
   issues; `make pcb-fab` reports that the Gerbers, the drill file, both BOMs and both placement files
   agree; `make pcb-test` passes.
2. Every BOM line names a manufacturer, a manufacturer part number and an LCSC number. PCBWay buys
   from distributors, so no line depends on one parts library.
3. **Not checked: live stock.** The distributor sites did not give stock figures to an automated
   check. The last stock read is in [parts.md](parts.md) (JLCPCB search, 2026-11-14); then only L1
   was short. PCBWay's parts quote is the stock check: read it line by line before you pay.
4. Every part is bought by PCBWay except the nice!view, which you solder onto J2 (5 joints).

### Substitutions

What PCBWay may replace if a part is short. Note 8 in step 5 says the same to them.

| Part | Rule | Why |
|---|---|---|
| U1, L1, Y1 | Exact | U1 is the chip. L1 and Y1 are Raspberry Pi's reference parts for the 1.1 V regulator and the clock |
| U2, U3, U4, J1 | Exact | Pinout and footprint. A SOT-23 lookalike can have another pin order |
| LED1 to LED8 | Exact | Side-emitting SK6812 SIDE-A; the firmware drives its protocol and the case its light bars |
| ENC1, ENC2 | Exact | The firmware counts this detent pattern, and the case fits this shaft height |
| SW13, SW14 | Exact | The footprint is drawn for this button |
| SW1 to SW12 | HanElectricity CPG151101S11-2 or Kailh CPG151101S11 | Same dimensions ([parts.md](parts.md#substitutions-i-made-and-what-to-check), note 3) |
| J2 | Any straight 1 x 5, 2.54 mm male header, 2.5 mm body, 3 mm tail, 6 mm mating pin | The display height depends only on these three sizes |
| F1 | Any 1206 resettable fuse, 0.5 A hold | |
| Resistors, capacitors | Generic, same value, size, tolerance, voltage rating, dielectric | |

No part of the board had to change for turnkey assembly: no line is known to be unavailable. If the
quote says one is, the table above says what may replace it; a part marked exact that is gone needs
a board change, not a substitute.

## What PCBWay fits, what you fit

| Face | Parts | How |
|---|---|---|
| Bottom | 75 surface-mount parts: U1 to U4, Y1, L1, F1, J1, the LEDs, the hot-swap sockets, the buttons and every resistor and capacitor | Stencil and reflow |
| Top | 3 through-hole parts: ENC1 and ENC2 (Alps EC11E18244AU) and J2 (1 x 5 male header) | Hand or selective soldering. Their pins come out on the bottom face, among the surface-mount parts, so wave soldering does not fit |
| - | C13 | Not fitted (do not populate) |
| Top, on J2 | The nice!view | You, after delivery ([assembly.md](assembly.md#9-solder-the-display)) |
| - | Switches and keycaps | You. They plug into the hot-swap sockets; no solder |

## What you send

| File | What it is |
|---|---|
| `pcb/fab/macropad-gerbers.zip` | 11 Gerber layers and 2 drill files |
| `pcb/fab/bom-pcbway.csv` | Bill of materials: 27 lines, 78 parts. Columns `Item #, Designator, Qty, Value, Package, Type, Manufacturer, Mfg Part #, LCSC Part #`. `Type` is PCBWay's: `Surface mount`, `Thru-hole` (ENC1, ENC2, J2) or `Hybrid` (J1: surface-mount pins plus plated shell legs) |
| `pcb/fab/centroid-pcbway.csv` | Centroid file: position, side and rotation of all 78 parts. Columns `Designator, Footprint, Mid X, Mid Y, Layer, Rotation, Comment`, in mm from the board's lower-left corner. PCBWay needs only the surface-mount rows; the three through-hole rows tell them where those parts go |
| `docs/images/pcb/assembly-bottom.svg` | Polarity drawing of the bottom face |
| `docs/images/pcb/assembly-top.svg` | Drawing of the top face: where the encoders and J2 go |

C13 is in neither file: it is not fitted (see [parts.md](parts.md#assembled-by-pcbway)).

The files in the repository belong to the board in `pcb/kicad/`. `make pcb-fab` checks that: every
Gerber is newer than the board file, the drill file has one hole per via, both BOMs, both placement
files and the circuit name the same parts, C13 is in none of them, every line has a manufacturer part
number, every `Type` matches the part's pads on the board, and every placement point lies on its own
part. `make pcb-test` checks that the order files were written from the committed board (its SHA-256
is in `pcb/fab/board-sha256.txt`).

## 1. Check the files (optional, needs Docker)

Skip this if you did not change anything.

1. Run `make pcb-check`. It must end with `Found 0 violations` and `Found 0 unconnected items`.
2. Run `make pcb-fab`. It must end with `assembly files: 78 assembled parts, 3 of them through-hole,
   1 do-not-populate; Gerbers, drill file, both BOMs and both placement files agree`.
3. Run `make pcb-test`. It must end with `OK`.
4. Open `pcb/kicad/macropad.kicad_pcb` in KiCad 9 and look at it. A person's eyes are a check too.

## 2. Start the assembly quote

PCBWay's assembly quote page holds both the assembly and the board options, and puts both in one
cart. Log in first, so the quote is saved.

1. Open PCBWay's assembly quote form, `pcbway.com/quotesmt.aspx`.
2. Fill the assembly part of the form as in the table below.
3. Fill the PCB part of the same page as in step 3.
4. Press **Save to Cart**.

| Field | Choose | Why |
|---|---|---|
| Service type | **Turnkey** | PCBWay buys every part |
| Board type | **Single pieces** | One design, 84 x 82.5 mm. PCBWay may still add rails: see note 2 in step 5 |
| Assembly side(s) | **Bottom side** | Every surface-mount part is on the bottom: one stencil, one reflow. The three top parts are through-hole; they are counted in Number of Through-Hole Parts, not here. "Both sides" may get a quote for a second SMT side the board does not have |
| Quantity | **2** | Boards to assemble |
| Contains sensitive components/parts | **Yes** | Guess: the QFN-60 and the LEDs are moisture-sensitive. Their MSL ratings are not checked here; answering Yes only makes PCBWay handle them with care |
| Do you accept alternatives/substitutes made in China? | **Yes** | So PCBWay can fill the generic lines without waiting. Note 8 in step 5 limits it: the parts in [Substitutions](#substitutions) marked "exact" stay exact |
| Function test | No | There is no test procedure for them; you run the hardware test yourself ([flashing.md](flashing.md)) |
| Firmware loading | No | You copy `macropad.uf2` over USB in a minute |
| Number of Unique Parts | **27** | The BOM lines |
| Number of SMD Parts | **75** | Bottom face, J1 included |
| Number of BGA/QFP Parts | **1** | U1, QFN-60 at 0.4 mm |
| Number of Through-Hole Parts | **3** | ENC1, ENC2, J2 |
| Everything under Customized Services | Default (none) | |

## 3. Board options

These are on the same quote page, under PCB Specifications.

| Option | Choose | Why |
|---|---|---|
| Size | 84 x 82.5 mm | The board outline |
| Quantity | 5 | 2 assembled, 3 bare |
| Layers | 4 | |
| Thickness | 1.6 mm | The case model assumes it (`board.thickness` in `board.toml`) |
| Solder mask | Green | The solder mask dams between the QFN-60 pads and at the USB-C are about 0.20 mm. Black mask risks losing them. The PCB edge then shows green inside the case's USB opening; the case pictures draw it black. |
| Silkscreen | White | |
| Surface finish | ENIG | Flat pads for the 0.4 mm pitch QFN-60 |
| Copper weight | 1 oz outer, default inner | No high-current track |
| Min track and gap | 0.15 mm (6 mil) | The board's smallest |
| Min hole | 0.3 mm | The via drill |
| Impedance control | No | Full-speed USB over 15 mm. No impedance was calculated for this board. |
| Product number | "Specify a location" | The bottom silkscreen carries `WayWayWay` for it. PCBWay's help page "Notes of Product No on Your PCB" says to choose this option. Without it the number may go elsewhere and `WayWayWay` stays on the board. |
| Everything else | Default | |

The board's 0.6 mm vias with 0.3 mm drills have a 0.15 mm ring, exactly PCBWay's standard minimum
(capability page, read 2026-11-14). Check their page on the day you order.

## 4. Upload the files

In the cart, the order asks for the files.

1. Upload `macropad-gerbers.zip` as the Gerber file. Check what the site detected:
   **4 layers, 84 x 82.5 mm**. If it shows something else, stop.
2. Look at the preview of both faces. Compare with these pictures.

   <img src="images/pcb/render-top.png" alt="Bare board, top face" width="48%"> <img src="images/pcb/render-bottom.png" alt="Bare board, bottom face" width="48%">

3. Upload `bom-pcbway.csv` as the BOM. If the form asks for `.xls` or `.xlsx`, open the CSV in a
   spreadsheet and save it as `.xlsx`. Do not change a cell.
4. Upload `centroid-pcbway.csv` as the centroid file.
5. Upload `assembly-bottom.svg` and `assembly-top.svg` as other files (assembly drawings). If the
   form takes only one file there, zip the two.
6. Paste the notes in step 5 into the order's remark field.

If the upload page fails, PCBWay takes the files by e-mail to their service address, subject
"Files for order number" and the order number.

## 5. Notes to paste into the order

```
Turnkey assembly on 2 of the 5 boards: SMT on the bottom side only, plus
3 through-hole parts on the top side.

1. Bottom side: all 75 surface-mount parts, one stencil, reflow. Top side: three
   through-hole parts only, ENC1, ENC2 (Alps EC11E18244AU) and J2 (1x5 male header).
   No top stencil is needed. Their pins come out on the bottom side next to
   surface-mount parts (R10 to R13 near the encoders): please hand or selective
   solder them, no wave.
2. Please add 5 mm rails on the top and bottom edges only, if you need rails. No
   breakaway tab between X 37 and X 47 mm on the top edge: the USB-C receptacle J1
   overhangs that edge by 0.5 mm. The LED bodies sit flush with the left and right
   edges: no rail or tab there.
3. Please confirm that solder mask dams stay between the QFN-60 pads (U1, 0.4 mm
   pitch) and at the USB-C receptacle J1. The dams are about 0.20 mm.
4. The USB-C shell slots and the encoder slots have 0.20 mm copper rings. Please
   accept these, or tell us before production.
5. ENC1, ENC2: the encoder body and both mounting lugs flat on the board, shaft
   square to the board. Solder the two lugs as well as the five pins.
6. J2: plastic body flat on the top side, the SHORT pin ends (3 mm) through the
   board, the long pins (6 mm) pointing up. We solder a display onto the long pins.
   Do not trim the long pins.
7. L1 (inductor): the part's dot goes on the +1V1 pad, the pad with the silkscreen
   dot. Y1 (crystal): pin 1 on XIN, pad 1, the marked corner. LED1 to LED8: the
   light-emitting side faces out of the board edge.
8. Exact parts, no substitutes: U1 (RP2354A), L1 (Abracon
   AOTA-B201610S3R3-101-T), Y1 (Abracon ABM8-272-T3), U2, U3, U4, J1,
   LED1 to LED8, ENC1, ENC2, SW13, SW14.
   Allowed alternatives: SW1 to SW12 may be Kailh CPG151101S11. J2 may be any
   straight 1x5 2.54 mm male header with a 2.5 mm plastic body, 3 mm tail and
   6 mm mating pin (a 40-pin strip cut to 5 pins is fine). F1 may be any 1206
   resettable fuse with 0.5 A hold current. Resistors and capacitors may be
   generic parts of the same value, size, tolerance, voltage rating and
   dielectric. Please list every substitution in the quote.
9. C13 is not fitted (do not populate). It is not in the BOM or the centroid file.
10. The rotations in the centroid file are KiCad's angles, also for the bottom
    side. Please send placement photos or a preview before reflow, so we can check
    each part against assembly-bottom.svg.
11. Please print the PCBWay product number on the "WayWayWay" text on the bottom
    silkscreen.
```

## 6. Check every part before reflow

This step matters most. Nobody has seen this board in an assembler's preview yet.

**Position.** Each placement point is the centre of the part body, read from the footprint's
fabrication outline. For J1 that is the centre of the receptacle, not of its SMD pad row (4 mm
behind it); for the LEDs it is the centre of the LED body, not of its pads (0.525 mm to the side).
`make pcb-fab` checks that every point lies inside its part's courtyard.

**Rotation.** The centroid file carries KiCad's rotation of each footprint, unchanged, also for the
bottom-side parts. That is a choice, not a proven convention. Community exporters write (180 - r) for
bottom-side parts and disagree with each other on the extra turn per package. So expect some parts to
show up turned by 90° or 180° in the photos or the preview. The table is the checklist: tick every row
before you approve.

Compare with the bottom assembly drawing:

<img src="images/pcb/assembly-bottom.svg" alt="Assembly drawing, bottom face" width="70%">

| Part | What must be right |
|---|---|
| U1 (RP2354A) | Pin 1 dot on the board's pin 1 mark |
| U2 (AP2112K), U3 (USBLC6), U4 (74LVC1T45) | Pin 1. A SOT-23 turned by 180° still fits its pads and is wrong. |
| LED1 to LED8 | The light-emitting side faces out of the board edge |
| L1 (inductor) | The part's dot sits on the +1V1 pad (pad 1), next to the silkscreen dot, at the end toward R7. This follows Raspberry Pi's datasheet (Figs. 25, 26, 28) and its Minimal board; Abracon's drawing labels the dot "+". No substitute. |
| J1 (USB-C) | Mouth at the board edge, shell pins in their slots. Body over its pads, not shifted along the board. |
| Y1 (crystal) | Pin-1 corner on the XIN pad (pad 1). Pads 1 and 3 on the crystal nets, 2 and 4 on ground. A 90° turn puts the crystal across the ground pads and stops the clock. |
| R10 to R13 (3.3 kΩ) | Next to the encoder pins at both back corners |
| C13 | Empty. Its pads may carry a little solder. |
| SW1 to SW12 (hot-swap sockets) | The two contacts on their two large pads, the body between the holes |
| SW13, SW14 (buttons) | All four legs on their pads, as in the drawing |
| ENC1, ENC2 (top) | Shaft up, body flat on the board, the three pins in the holes marked A, C, B on the top silkscreen (left of each shaft) |
| J2 (top) | Plastic body on the top face, long pins up |

Write down every rotation the assembler had to fix and open an issue: the lasting fix belongs in
`pcb/gen/fab.py`, not in a hand-edited CSV. The CSV is generated.

## 7. Before you pay

1. The layer count, the size, the mask colour and the quantities (5 boards, 2 assembled) are right.
2. Assembly side is **Bottom side**, with one stencil, and 3 through-hole parts entered.
3. All 27 BOM lines are quoted with the right part, and no substitute for U1, L1 or Y1.
4. The notes from step 5 are in the order.
5. You accept that this is an untested design.

PCBWay reviews the files before production and may send engineering questions (EQ). Answer each one; do
not let a question time out into their default.

## 8. Order the rest

The board house does not fit these. Buy them yourself. Numbers, notes and a shopping list with
spares are in [parts.md](parts.md).

1. 1 x nice!view. Leave its kit sockets out: they are too tall for the case (see parts.md, note 6).
2. 12 x MX-style switches and 12 x 1u keycaps.
3. 6 x M2 socket-head cap screws (M2 x 10 for a printed case, never 12; M2 x 8 for a milled one), a
   1.0 mm cover glass lens with a printed black mask, thin double-sided tape, a 2.5 mm foam pad and six
   0.8 mm foam rings. The feet are printed.
4. A milled case, only after a printed one closes on measured parts ([prototype.md](prototype.md)):
   send `cad/exports/cnc/top.step`, `cad/exports/cnc/base.step`, `cad/exports/drawings/top.pdf`,
   `cad/exports/drawings/base.pdf` and `cad/exports/drawings/engraving_underside.dxf` for the laser
   mark. Do not send the STL files. Part numbers MP-CASE-TOP-CNC and MP-CASE-BASE-CNC, revision A, one
   of each per pad. The STEP files are the master; the sheets carry the tolerances. Material and finish
   are on the sheets: 6061-T6, bead blast, clear anodise to MIL-A-8625 Type II Class 1 (natural
   silver), the six tapped M2 holes masked or chased after anodising, the S1 boss face (top) and the S1
   counterbore seat (base) masked for the case ground, ISO 2768-m with the critical fits toleranced.
   Ask the shop to confirm in its quote: the 1.0 mm light-channel skin, the USB opening's rounds (they
   need a ball-nose or bull-nose cutter), laser marking after anodise, and the two centre tapped holes
   S3 and S4 (⌀1.6 x 4.2 mm, flat bottom, 3.0 mm full thread, 0.8 mm skin under the dish floor).
   `make cad` reads every exported STEP back and fails unless each is one closed solid. That read-back
   uses OCCT, the same kernel that wrote the files; no other CAD or CAM program has opened them here.
   The shop's CAM and design-for-manufacture review is the real check: ask for its findings and read
   them before you pay. Nothing has been milled yet.

The three bare boards carry no parts. To build one of them you need the parts in `bom-pcbway.csv`
and a hot-air station for the QFN-60.

## JLCPCB, the alternative

JLCPCB takes the same Gerbers. Its assembly uses its own parts library, so it has its own BOM and
placement file. Nobody has tried this order either.

| File | What it is |
|---|---|
| `pcb/fab/macropad-gerbers.zip` | The same Gerbers |
| `pcb/fab/bom-jlcpcb.csv` | 27 lines, 78 parts, columns `Comment, Designator, Footprint, LCSC Part #` |
| `pcb/fab/cpl-jlcpcb.csv` | Placement list for all 78 parts, columns `Designator, Mid X, Mid Y, Layer, Rotation` |

1. **Order number.** The board carries PCBWay's `WayWayWay`. JLCPCB's marker is `JLCJLCJLCJLC`. Set
   `PCBWAY_NUMBER_MARKER` in `pcb/gen/silk.py` to that text and run `make pcb`, or let JLCPCB print
   its number where it likes.
2. **Board.** As in step 3: 4 layers, 1.6 mm, green, ENIG, 5 boards. Order number mark "Specify a
   location" only if you changed the marker.
3. **Assembly.** Bottom side, 2 boards: the surface-mount parts on the bottom, and the encoders and
   J2 as through-hole parts on the top. Let JLCPCB add tooling holes; the board has three fiducials on the
   bottom face. Pick the assembly type that accepts all parts. Guess: the QFN-60, the USB-C receptacle,
   the hot-swap sockets and the through-hole parts need the standard type, not the economic one.
4. **Parts.** Upload the BOM and the placement list. Every one of the 27 lines must be matched and in
   stock. The inductor (C42411119) was short on 2026-11-14 (9 in stock, minimum buy 27): see
   [parts.md](parts.md#substitutions-i-made-and-what-to-check). Do not let the site pick a
   replacement on its own. Three parts have no drop-in replacement: the RP2354A, the SK6812 SIDE-A
   and the hot-swap socket.
5. **Preview.** Check every row of the table in step 6 in JLCPCB's placement preview. Drag J1, the
   LEDs and the hot-swap sockets onto their pads if they sit off: whether JLCPCB's library models have
   their origin at the body centre is not known.

Next: [assembly.md](assembly.md).
