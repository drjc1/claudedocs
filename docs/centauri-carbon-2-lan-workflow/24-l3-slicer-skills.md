# L3 · Slicer skills

The slicer is where most of the skill lives. Use OrcaSlicer daily, keep ElegooSlicer installed for CANVAS and device features, calibrate every new filament once, and keep your profiles in Git. Installing and connecting both slicers is in the OrcaSlicer and ElegooSlicer App guides; this tab teaches the settings and calibration.

## OrcaSlicer or ElegooSlicer

|  | OrcaSlicer | ElegooSlicer |
| --- | --- | --- |
| What it is | Community slicer, forked from Bambu Studio | Elegoo's fork of OrcaSlicer |
| Version | 2.5.2 stable at the time of writing; the CC2 needs 2.4.0 or later. 2.5 added Python plugins, Speed Dial, colour mixing and texture displacement | 1.5.3.4 at the time of writing, which merged most of Orca 2.4.2 |
| CC2 profile | Yes | Yes, tuned by Elegoo |
| CANVAS and device control | Elegoo Link host type for LAN send; test slot mapping in phase 1 | Built in: discovery, upload, monitoring, CANVAS |
| New features | First | Lag one Orca release or so |
| Linux | Mature: AppImage or a distribution package | Early-stage, may be unstable |
| Licence | AGPL-3.0 | AGPL-3.0 |

If you know one, you know about 95% of the other. Learn on Orca. Use ElegooSlicer whenever a job needs CANVAS features Orca can't drive, and for firmware-adjacent tasks.

## How profiles work

Every slice combines three presets:

| Preset | Holds | Changes when |
| --- | --- | --- |
| Printer | Bed size, nozzle, limits, start and end G-code | Rarely: a nozzle swap |
| Filament | Temperatures, flow ratio, pressure advance, cooling, max volumetric speed, retraction | Every new brand or type |
| Process | Layers, walls, infill, speeds, supports, brim | Per job type: draft, standard, strong, fine |

Rules:

- Never edit a system preset. Change it, then **Save as** a user preset that inherits from it.
- Name presets the way the App guides set out: process presets `CC2 0.4 · Draft`, `Standard`, `Strong` and `Fine`; filament presets with the same name as the filament in Spoolman, such as `Elegoo Rapid PETG Black`. Git holds the history, so dates stay out of the names.
- Orca 2.4 changed how profiles sync and shows a one-time warning. Read it before you rely on cloud sync. Local files plus Git is simpler, and this workflow keeps the slicers off the cloud.

## The settings that matter, tab by tab

### Quality

- **Layer height:** 0.20 mm standard, 0.12–0.16 for fine detail, 0.28 for drafts. Variable layer height smooths curved tops.
- **Line width:** leave the profile's values until you know why you'd change them.
- **Seam:** Aligned or Back for functional parts. Scarf seams hide the line on show parts.
- **Ironing:** a second pass on top surfaces. Use it for flat labels and lids.
- **Elephant foot compensation:** 0.1–0.15 mm for parts that must fit.

### Strength

- **Walls:** 2 for show, 3–4 for functional, 5–6 for bolted parts. Walls add strength faster than infill.
- **Top and bottom shells:** 4–5 top layers stop pillowing at 0.2 mm.
- **Infill:** 10–15% gyroid for general parts, 25–40% for load. Lightning infill for display models.

### Speed

- Start with Elegoo's speeds. The real ceiling is max volumetric speed, not mm/s.
- Slow outer walls for looks. Keep inner walls and infill fast.

### Support

- **Tree (auto)** for organic shapes. **Normal** for flat overhangs under functional surfaces.
- **Threshold angle** around 30–40° from vertical.
- **Top Z distance** 0.2 mm for PLA. The second-material interface trick is in L6.
- **Paint-on supports** and **support blockers** beat global settings.

### Others

- **Brim** for tall, thin or warping parts (ASA, ABS).
- **Fuzzy skin** for grips. **Spiral vase** for single-wall vases and test cubes.

### Multimaterial

- **Prime tower** keeps colours clean. **Flush into infill or supports** reuses some purge.
- **Flush volumes** matrix: dark to light needs more. Tune it once you've seen bleed.

## Model preparation

1. **Orient for strength.** Layers are the weak direction. Put loads along the layers, not across them.
2. **Orient for overhangs.** Rotate to cut supports before adding them.
3. **Cut** big parts with the cut tool and its connectors (dowels, dovetails). This is how 19-inch panels fit the bed.
4. **Modifiers:** a height-range modifier changes settings for part of a model, such as more walls round a bolt hole.
5. **Text and emboss:** label parts with their name and version in the slicer or in CAD.
6. **Plates:** keep one project 3MF with several plates per job, saved in the model's `print/orcaslicer/` or `print/elegooslicer/` folder.

## Calibration order (per new filament)

Run these from Orca's Calibration menu, in this order. Each depends on the one before.

1. **Temperature tower.** Pick the coolest temperature with good layer bonds and bridges.
2. **Flow rate.** Two passes: coarse, then fine. Pick the smoothest top surface.
3. **Pressure advance.** Use the pattern method and read it as Ellis' guide describes. Original Centauri Carbon owners report 0.020–0.035 for PLA, so expect a similar range.
4. **Retraction.** The shortest length that stops stringing.
5. **Max volumetric speed.** Find where extrusion fails, then set about 10% below.
6. **Tolerance test.** Gives the hole and peg clearances for this filament. Feed them into CAD (L4).
7. **Advanced, later:** adaptive pressure advance and VFA (vertical fine artefacts).

Save each result into the filament preset. Write the numbers in Documentation.

## Profiles in Git

1. Export a preset bundle from Orca, or copy the user preset folder:
   - Windows: `%APPDATA%\OrcaSlicer\user\default\`
   - Linux: `~/.config/OrcaSlicer/user/default/`
2. Put it in the models repo's `slicer-profiles/orcaslicer/` folder (ElegooSlicer exports go in `slicer-profiles/elegooslicer/`).
3. One commit per calibration, with the test results in the commit message.
4. Tag known-good sets, for example `profiles-YYYY-MM-pla-petg`.

Optional: [spoolman2slicer](https://pypi.org/project/spoolman2slicer/) writes OrcaSlicer filament presets from your active Spoolman spools, which keeps the names matching. Try it once Spoolman holds real spools.

## Done when

- [ ] Both slicers installed from the App guides; LAN printing works from each
- [ ] Tested whether stock Orca drives CANVAS slot mapping, and recorded the answer
- [ ] Read every Orca settings group once with the wiki open
- [ ] Full calibration run for PLA and PETG
- [ ] Draft, Standard, Strong and Fine process presets saved
- [ ] Profiles committed to `slicer-profiles/` and tagged

## Sources

- [OrcaSlicer wiki](https://www.orcaslicer.com/wiki) (every setting explained)
- [OrcaSlicer calibration guide](https://www.orcaslicer.com/wiki/guides/calibration_guide) and [pressure advance](https://www.orcaslicer.com/wiki/calibration/pressure_advance_calib.html)
- [OrcaSlicer 2.5 release notes](https://www.orcaslicer.com/wiki/releases/release_2_5_0_alpha) and [2.4.1 notes](https://www.orcaslicer.com/wiki/releases/release_2_4_1) (profile-sync warning)
- [ElegooSlicer releases](https://github.com/elegoo-repo/ElegooSlicer/releases) (1.5.3.4, Linux early stage)
- [Printago: ElegooSlicer explained](https://printago.io/blog/elegoo-slicer)
- [SimplyPrint CC2 compatibility](https://simplyprint.io/compatibility/elegoo-centauri-carbon-2) (Orca and ElegooSlicer profiles)
- [Ellis' Print Tuning Guide](https://ellis3dp.com/Print-Tuning-Guide/articles/index_tuning.html)
- [Hark Tech: Orca settings for the Centauri Carbon](https://harktech.co.uk/help/orca-slicer-centauri-carbon-settings) (PA range on CC1)
- [spoolman2slicer](https://pypi.org/project/spoolman2slicer/) (Orca user folder paths)
