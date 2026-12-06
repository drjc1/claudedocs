# L1 · Foundations

L1 gets the printer on the bench, calibrated and printing clean PLA in one weekend. Learn the vocabulary first, because every later tab uses it. The network, LAN Only Mode and firmware steps live in Part 1; this tab covers the physical side and the skill.

## How FDM printing works

1. **CAD** makes a solid model. You export it as STL, 3MF or STEP.
2. **The slicer** cuts the model into layers and plans every line the nozzle draws. It writes G-code: plain-text motion and temperature commands.
3. **The extruder** grips 1.75 mm filament and pushes it into the **hotend**, which melts it.
4. **The nozzle** lays a thin bead along each path. The **part-cooling fan** sets it. The bed drops one layer and it repeats.
5. **CoreXY** means two motors work together to move the toolhead in X and Y. The bed only moves in Z. That is why the CC2 can run fast without throwing the part around.

Nearly every print problem is one of four things: the first layer, the amount of plastic, the temperature, or geometry that asks for something FDM can't do.

## Vocabulary you need on day one

| Term | Meaning | Where you set it |
| --- | --- | --- |
| Layer height | Thickness of each layer, usually 0.2 mm on a 0.4 mm nozzle | Process › Quality |
| Line width | Width of each extruded bead, usually 0.42 to 0.45 mm | Process › Quality |
| Walls (perimeters) | Outline loops of each layer. Most of a part's strength lives here | Process › Strength |
| Top and bottom shells | Solid layers that close the top and bottom | Process › Strength |
| Infill | Internal lattice: pattern and percentage | Process › Strength |
| First layer and Z offset | Gap between nozzle and bed on layer 1. The CC2 sets it automatically | Printer calibration |
| Bed mesh | Map of the bed's flatness that the printer compensates for | Printer calibration |
| Flow ratio | Multiplier on how much plastic is pushed. Tuned per filament | Filament settings |
| Pressure advance | Pushes a little early and eases off early so corners stay sharp | Filament settings |
| Max volumetric speed | Most plastic the hotend can melt per second, in mm³/s. Caps real speed | Filament settings |
| Input shaping | Firmware cancels frame vibration (ringing). The CC2 measures it itself | Printer calibration |
| Retraction | Pulls filament back before travel moves to stop stringing | Filament or printer settings |
| Overhang | Part of a layer hanging past the layer below. Past about 45° it needs help | Supports, orientation |
| Bridge | A span printed in mid-air between two supports | Process › Quality |
| Seam | Where each wall loop starts and ends. Leaves a visible line | Process › Quality |
| Brim | Extra loops round the base to stop corners lifting | Process › Others |
| Purge, flush and prime tower | Waste plastic pushed out when CANVAS changes colour | Multimaterial settings |
| Elephant's foot | First layers squashed wider than the rest | Process › Quality |
| Warping | Corners lifting as the part cools and shrinks | Material, enclosure, brim |
| Stringing | Fine hairs between parts from oozing during travel | Temperature, retraction, drying |

## Your printer at a glance

| Item | Centauri Carbon 2 Combo |
| --- | --- |
| Motion | CoreXY, up to 500 mm/s and 20,000 mm/s² acceleration |
| Build volume | 256 × 256 × 256 mm |
| Nozzle | Hardened steel, up to 350 °C (abrasive carbon-fibre blends are fine) |
| Chamber | Enclosed, with a smart grille that vents warm air for PLA and PETG |
| Multicolour | CANVAS: 4 spools, RFID tag reading, auto refill, tangle detection |
| Sensing | 31 sensors, including runout, clog, cutter and fan checks |
| Calibration | Full auto: input shaping, bed mesh, Z offset |
| Noise | Under 45 dB in quiet mode (Elegoo's figure) |
| Control | Touchscreen and the slicers over LAN. The Elegoo Matrix app needs cloud mode, which this workflow doesn't use |
| Space | About 74 cm (29 in) of height for CANVAS and lid removal |
| Filament | 1.75 mm. Ideal: PLA, PETG, TPU, ABS, ASA, PLA-CF. Capable: PA, PC, PET and CF blends |

## Site and bench

- **Place.** A solid bench or a heavy shelf, not a wobbly table. The printer throws its weight around at speed.
- **Height.** Leave about 74 cm above the bench for the CANVAS and lid.
- **Air.** A room with a window or an exhaust path. PLA and PETG are mild. ABS and ASA need venting outdoors.
- **Heat and damp.** Not the roof space, not direct sun. Filament absorbs moisture, so keep spools in a dry box.
- **Network.** The static lease, the `printer.lan` name and the withheld gateway are set up in Part 1.
- **Fire.** Smoke alarm in the room. A small CO₂ or powder extinguisher nearby is cheap insurance.

## Tool kit

| Tool | Why |
| --- | --- |
| Digital calipers (0.01 mm) | You will measure everything: walls, holes, fit tests |
| Flush cutters | Clean filament ends and remove supports |
| Deburring tool and a hobby knife | Edges, holes and brims |
| Thin metal scraper | Lifting stubborn prints. Use it flat, away from your hand |
| 99% isopropyl alcohol, lint-free wipes | Clean the build plate every few prints |
| Dish soap and warm water | Deep-clean the plate when IPA stops working |
| Glue stick (PVA) | Release layer for PETG and TPU, adhesion for ABS and ASA |
| Nitrile gloves | Keep skin oil off the plate |
| Dry box with a hygrometer | Store open spools under 20% relative humidity |
| Spare 0.4 mm CC2 nozzles | Wear part. Buy CC2-specific only |
| Hex keys and a small Phillips driver | Maintenance. The printer ships with a basic set |
| Later: heat-set insert tip for a soldering iron | Brass threads in plastic (L6) |

## First-run sequence

1. **Unbox.** Remove every transit screw, tie and foam block. The quick-start sheet marks them. Keep the box for 12 months.
2. **Fit CANVAS.** Mount the bracket, hub, PTFE tubes and spool holders as the manual shows.
3. **Network and LAN Only Mode.** Follow Part 1 steps 1 to 6.
4. **Update firmware first.** Do this before the long calibration. Reviewers who calibrated first had to wait again after the update. The update needs the gateway back for a while: Part 1 says how to undo the block temporarily.
5. **Run full calibration.** Input shaping, then bed levelling. Allow about 15 minutes and stay in the room.
6. **Load filament.** Tap an RFID spool against CANVAS to read it, or enter brand, type and colour on screen for untagged spools. Add the spool to Spoolman at the same time (Part 4).
7. **Print the built-in test file** from the printer's local storage.
8. **Set up both slicers** from the App guides, then print your first sliced model.

## First five prints

| # | Print | What it teaches |
| --- | --- | --- |
| 1 | Built-in test model | The printer works as shipped |
| 2 | 20 mm calibration cube | Measure X, Y and Z. Within ±0.1 mm is good |
| 3 | 3DBenchy | Overhangs, bridges, small details. The standard torture test |
| 4 | A four-colour model | CANVAS loading, colour mapping, purge waste |
| 5 | Something useful: a cable clip or a spool adapter | Printing for a real need |

## Reading the first layer

- **Good:** lines touch with no gaps, the surface is flat and slightly glossy, and it can't be scratched off with a nail.
- **Too high:** round, separate lines with gaps. Re-run calibration and clean the plate.
- **Too low:** see-through, rough or ridged lines; the nozzle scrapes. Re-run calibration and check for debris under the plate.
- **Patchy:** fingerprints. Wash the plate with dish soap and dry it.

## Safety habits

- Watch the first layer of every print, and the whole of your first ten prints.
- Never reach in while the toolhead is moving. The nozzle runs at 200 to 350 °C.
- Keep firmware current. Earlier Centauri Carbon firmware once carried a thermal runaway warning, so read release notes.
- Unplug before any work on the hotend or wiring.

## Done when

- [ ] Printer sited with height, air and a smoke alarm
- [ ] Firmware updated and full calibration run
- [ ] Built-in test print done
- [ ] Cube measured within ±0.1 mm
- [ ] Benchy printed and photographed
- [ ] First four-colour print done
- [ ] One useful part printed
- [ ] Documentation entry written for the first session

## Sources

- [Elegoo CC2 Combo product page](https://us.elegoo.com/collections/canvas/products/centauri-carbon-2-combo) (31 sensors, smart grille, under 45 dB)
- [CC2 Combo manual summary](https://manuals.plus/asin/B0G4TPZPZM) (500 mm/s, 20,000 mm/s², 29 in clearance)
- [MatterHackers CC2 Combo](https://www.matterhackers.com/r/HJsr9z) (supported filaments)
- [Fabbaloo hands-on, part 2](https://www.fabbaloo.com/?p=234420) (update firmware before calibrating)
- [Tom's Hardware launch report](https://www.tomshardware.com/3d-printing/elegoos-centauri-carbon-2-combo-budget-3d-printer-is-now-available-brings-four-color-printing-to-an-accessible-price-point) (RFID tap-to-load)
- [Elegoo CC2 Combo wiki](https://wiki.elegoo.com/en/centauri-carbon-2-combo)
- [Printer Hub: Centauri Carbon known issues](https://printer-hub.ru/en/posts/elegoo-centauri-carbon-known-issues) (firmware thermal runaway note)
