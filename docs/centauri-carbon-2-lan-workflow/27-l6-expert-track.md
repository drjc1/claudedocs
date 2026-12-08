# L6 · Expert track

Expert means you predict how a part will print before you slice it, design around the process rather than fight it, and can explain any failure from the part alone. This tab is the long tail after the first six months.

## Skill ladder

| Area | Competent (month 2) | Proficient (month 6) | Expert (month 12+) |
| --- | --- | --- | --- |
| Printer | Calibrates, maintains, swaps nozzles | Diagnoses mechanical faults | Rebuilds the toolhead; reads logs |
| Slicer | Uses tuned presets and supports | Modifiers, per-object settings, multicolour | Adaptive PA, VFA, plugins, CLI slicing |
| Materials | PLA, PETG | ASA, TPU, drying discipline | Nylon-CF, PC, annealing |
| Design | Remixes, simple OpenSCAD | Parametric parts that fit first time | Snap fits, threads, print-in-place, assemblies |
| Workflow | Files saved in the models repo | Forgejo, Manyfold, Spoolman and Spooler v2 used daily | Every part reproducible from a tag |
| Diagnosis | Uses the symptom table | Finds root cause in one or two tests | Predicts failure from the model |

## Strength engineering

- **Walls beat infill.** Extra walls add strength faster than extra infill. Test it yourself with a hook and a bucket of water.
- **Orientation is the biggest lever.** Layer bonds are the weakest direction. Rotate so loads run along layers.
- **Hotter and slower bonds better.** Raise nozzle temperature for parts that take load, and cut fan for PETG and ASA.
- **Annealing PLA** in an oven raises heat resistance but shrinks and warps the part. Test on a coupon and measure before and after.
- **Test coupons.** Print a standard hook or bar per material and profile, load it to failure, and log the result.

## Hardware in plastic

| Method | Use | Notes |
| --- | --- | --- |
| Heat-set brass inserts | Threads you'll undo often | Size the hole to the insert maker's spec; set with a soldering-iron tip |
| Captive hex nuts | Cheap, strong threads | Hex pocket 0.2–0.3 mm over across-flats |
| Self-tapping screws | Light, rarely undone joints | Pilot hole about 85% of the screw's major diameter; test first |
| Pause at layer | Embed magnets, nuts, weights | Add a pause in the slicer at the layer above the pocket |
| Press-fit bearings and pins | Shafts, hinges | Use your measured press-fit clearance |

## Multi-material tricks with CANVAS

- **Support interface in a second material.** PETG barely bonds to PLA and vice versa. Use it as the support interface for clean, flat undersides.
- **Colour only where it shows.** Put colour on the top layers or a label inlay. Purge waste drops sharply.
- **Functional pairs.** TPU feet on PLA or PETG bodies, printed in one job where the materials bond. Test adhesion first.
- **Flush tuning.** Measure purge per swap from the slicer estimate. Trim the flush matrix until bleed just appears, then back off.

## Post-processing

- Sand from 120 to 400 grit, wet for the finer grits. Filler primer hides layer lines before paint.
- Acetone vapour smooths ABS only. Do it outdoors, away from ignition sources.
- Ironing gives flat tops; fuzzy skin gives grip. Both are slicer-side.
- Deburr holes and run a drill or reamer through critical ones.

## Advanced slicer work

- **Adaptive pressure advance:** a PA value per speed and acceleration band.
- **VFA calibration:** finds the speeds that leave fine vertical lines.
- **Variable layer height and modifiers:** fine layers only where curves need them.
- **OrcaSlicer 2.5 features:** Python plugins, Speed Dial command search, colour mixing from loaded filaments, texture displacement, and an experimental sketch-based Design tab.
- **CLI slicing:** Orca runs headless, so a script (or the orca-mcp server in Part 6) can slice a tagged design into a ready-to-print 3MF.

## Design mastery

- **Snap fits and living hinges:** PETG or nylon; design the strain, not just the shape.
- **Threads:** BOSL2 threading modules for printable bolts, lids and jars.
- **Print-in-place:** hinges and chains printed assembled, using your clearance numbers.
- **Design for assembly:** alignment pins, chamfered lead-ins, and no fastener you can't reach.
- **Publishing:** put finished designs on Printables or 3dprint.social with a parametric source and a licence.

## Capstone project ideas

1. **Rack set:** 1U and 2U blanks, a split 19-inch keystone panel and cable lacing bars in ASA.
2. **Single-board-computer NAS enclosure** for a SATA HAT and several drives, with airflow.
3. **Small electronics cases** for microcontroller or serial-adapter boards, with rack ears.
4. **Internal mount** to fit a single-board computer inside an old device you're repurposing.
5. **Labelling system:** multicolour port and cable labels from an OpenSCAD generator.
6. **10-inch mini rack** from rackstack or HomeRacker, modified in your own source.

## Firmware notes

The firmware comparison (stock, COSMOS, Neme77), the decision point and the COSMOS install steps are in Part 1. Extra notes:

- **Why not Neme77.** It is a small stock-based mod. COSMOS gives the same access and far more, from a larger team. Root SSH plus an open port 80 is a security trade worth weighing.
- **Brick history.** The first 26.10.0 CC2 files were pulled over an edge case that could leave a printer inoperable. Read the changelog and recent issues before every COSMOS install or upgrade.
- **Warranty.** OpenCentauri reports no known denied claims after third-party firmware, but Elegoo hasn't stated a position. Ask your retailer before flashing.
- **Old profiles.** Under COSMOS, slicer profiles that call `M729` or `M8213` trigger an emergency stop. Use only the COSMOS CC2 OrcaSlicer profile.
- **No plugins.** The stock mainboard has very little headroom, so add no Klipper plugins.
- **RFID.** The COSMOS docs say CANVAS RFID reading isn't implemented, while the release notes mention OpenRFID spool reading. Check which is current before relying on tags.
- **After a COSMOS switch,** run machine calibration, then the whole L3 calibration suite again, and log a Decision row in the Changelog.

## Done when (expert criteria)

- [ ] Printed functional parts in nylon-CF or PC that survived real use
- [ ] Used heat-set inserts, captive nuts and a pause-at-layer insert in one design
- [ ] Printed with a second-material support interface
- [ ] Ran adaptive PA and VFA calibration
- [ ] Completed three capstone projects, each reproducible from a Git tag
- [ ] Published one parametric design with source and licence
- [ ] Diagnosed five failures from the part alone, before checking settings

## Sources

- [OrcaSlicer 2.5 release notes](https://www.orcaslicer.com/wiki/releases/release_2_5_0_alpha)
- [OrcaSlicer adaptive pressure advance](https://www.orcaslicer.com/wiki/calibration/adaptive_pressure_advance_calib)
- [OrcaSlicer CLI and plugins](https://orcaslicer.com/wiki/index.html)
- [BOSL2 wiki](https://github.com/BelfrySCAD/BOSL2/wiki/Home)
- [OpenCentauri COSMOS](https://github.com/OpenCentauri/cosmos) and [releases](https://github.com/OpenCentauri/cosmos/releases)
- [COSMOS docs](https://docs.opencentauri.cc/klipper-conversion/cosmos/cosmos/)
- [Neme77 CC2 community firmware](https://github.com/Neme77/centauri-carbon-2-community)
- [rackstack](https://github.com/jazwa/rackstack) · [HomeRacker 19-inch](https://makerworld.com/en/models/1503491)
