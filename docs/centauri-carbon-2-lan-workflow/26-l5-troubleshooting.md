# L5 · Troubleshooting and maintenance

Most print failures come from four causes: a dirty plate, wet filament, a profile not tuned for that spool, or geometry FDM can't print. Check them in that order and change one thing at a time. Expect to be your own mechanic. Stack problems (MQTT, Spooler v2, Spoolman, Home Assistant) are in each Part's troubleshooting section.

## Diagnosis order

1. **First layer.** Is the plate clean and the first layer even? Wash the plate before anything else.
2. **Filament.** Is it dry? Popping, hissing or fuzzy strings mean wet.
3. **Profile.** Right filament preset, right nozzle, right process? Re-slice from the tuned preset.
4. **Geometry.** Overhangs, thin walls, tiny contact areas? Fix in CAD or orientation.
5. **Mechanical.** Only now: belts, nozzle, fans, PTFE, CANVAS path.

## Symptom table

| Symptom | Likely causes | Fix |
| --- | --- | --- |
| Print won't stick | Oily plate, wrong bed temp, cold room, wrong plate side | Wash with dish soap; check temp; re-run calibration; glue stick for PETG and ASA |
| Corners lift (warping) | Material shrinkage; draught; low bed temp | Brim; close the chamber for ASA and ABS; preheat 10 min; mouse ears on corners |
| Elephant's foot | First layer squashed; bed too hot | Elephant foot compensation 0.1–0.15 mm; chamfer the bottom edge in CAD |
| Stringing | Wet filament; too hot; retraction | Dry the spool; temperature tower; retraction test |
| Blobs and zits | Seam placement; pressure advance off | Seam to Aligned or Back; re-run PA; try scarf seams |
| Gaps and thin walls (under-extrusion) | Too fast for the hotend; partial clog; wet filament; flow too low | Lower max volumetric speed; flow test; cold pull or nozzle swap |
| Rough, overfull top (over-extrusion) | Flow too high | Flow calibration, two passes |
| Layer shift | Collision with a curled edge; loose belt; something in the path | Reduce curling (cooling, orientation); check belts; clear the chamber |
| Ghosting and ringing | Vibration; loose bench | Re-run input shaping; firmer bench; lower outer wall acceleration |
| Z-banding | Uneven layers; temperature swings | Check Z rods; keep layer settings consistent; contact Elegoo if periodic |
| Pillowing on top | Too few top layers; low cooling | 5+ top layers; more fan; monotonic top fill |
| Droopy overhangs | Not enough cooling or too steep | More fan; slow overhangs; supports; reorient |
| Layers split apart | Too cool; too much fan; draught | Raise nozzle temp 5–10 °C; less fan for PETG and ASA; close chamber |
| Clog or click from extruder | Heat creep; debris; wet filament; too fast | Grille open for PLA; cold pull; nozzle swap; lower speed |
| Colour bleed | Flush volumes too low | Raise flushing for dark-to-light; prime tower; flush into infill |
| Spaghetti mid-print | Part detached; support failed | Better adhesion; brim; bigger support contact |
| Holes too small, pegs too big | Normal FDM shrink at curves | Use your tolerance test values in CAD |

## CC2 and CANVAS specifics

- **Load stuck in CANVAS.** Elegoo's wiki has a dedicated guide. Check the spool turns freely, the filament end is cut square, and the PTFE path has no kinks.
- **Error 1265 (filament not detected at toolhead).** Try another CANVAS port. If others work, reseat that feeder's motor connector, then replace the feeder unit. If every port fails, check the toolhead's filament detection board.
- **Errors 801 and 803 with an impossible nozzle temperature and a reboot loop.** Reported as a toolhead connection or thermistor fault. Power off, don't swap parts at random, export the log and contact Elegoo support.
- **Hotend parts.** CC2 hotends have reddish thermistor leads; first-generation ones are black. They are not interchangeable.
- **Firmware.** Only flash Centauri Carbon 2 files (version format like 02.00.02.00). The open-frame Centauri 2 uses a separate branch.
- **Error codes.** The CC2 wiki has pages for 101–104, 205 and 206, 304, 605, 701–707, 801–802, 1101–1102, many in 1211–1267, and 2003.
- **Printing log.** The wiki shows how to export it. Attach it to every support request with your purchase date.

## Maintenance schedule

| Interval | Task |
| --- | --- |
| Every print | Glance at the first layer; clear purge waste |
| Every 5–10 prints | Wipe the plate with IPA; check the nozzle for baked-on plastic |
| Weekly or 50 hours | Wash the plate with dish soap; empty the purge chute; check PTFE tubes for kinks |
| Monthly or 200 hours | Clean the model and heat-break fans; check belt tension; wipe the XY rods; vacuum the chamber |
| Every 3 months | Inspect CANVAS feeders and the cutter; re-run full calibration; check firmware and slicer updates |
| As needed | Swap the nozzle (abrasive filaments wear it); replace PTFE; cold pull after clogs |

Elegoo listed its CC2 maintenance tutorials as coming soon. Until they appear, the original Centauri Carbon wiki covers fan cleaning and routine maintenance on shared parts. Check part numbers before you follow a CC1 guide. These tasks are repeating tasks in the Task checklist.

## Spares worth holding

- Two CC2-specific 0.4 mm nozzles, and later one 0.6 mm for fast functional parts
- A metre of the correct PTFE tube
- A second build plate, so one is always clean
- Later: a CC2 hotend kit, once your retailer or Elegoo list spares

## Getting help

1. Search the CC2 wiki for the error code.
2. Export the printing log and photograph the failure from two angles.
3. Ask in the Elegoo Discord or Reddit with the slicer, preset, filament and photos.
4. For warranty, use Elegoo's support form or your retailer, with your purchase date. Check the retailer's terms: hotend, extruder and printer base often carry different periods, and nozzles, plates, heaters and thermistors are consumables.

## Done when

- [ ] Diagnosed and fixed three real failures, each with a Documentation entry
- [ ] Done a cold pull and a nozzle swap
- [ ] Cleaned the fans and checked belts once
- [ ] Maintenance tasks loaded into your task app as repeating tasks
- [ ] Spare nozzles, PTFE and a second plate on the shelf

## Sources

- [Elegoo wiki: error 1265](https://wiki.elegoo.com/centauri-carbon-2-combo/errorcode-1265)
- [Elegoo CC2 Combo wiki](https://wiki.elegoo.com/centauri-carbon-2-combo) (CANVAS load guide, error-code pages, maintenance coming soon)
- [Elegoo Centauri Carbon wiki](https://wiki.elegoo.com/Centauri-carbon) (fan cleaning, routine maintenance)
- [Printer Hub: CC2 known issues](https://printer-hub.ru/en/tags/elegoo-centauri-carbon-2) (801 and 803 loop, hotend leads, firmware format)
- [Printer Hub: Centauri 2 firmware branch](https://printer-hub.ru/en/posts/elegoo-centauri-2-known-issues)
