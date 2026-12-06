# OrcaSlicer

OrcaSlicer is the everyday slicer: it turns a model into G-code, sends it to the printer, and runs the calibration tests. It is also the slicer Claude can drive through orca-mcp.

## Install

1. Download the installer from OrcaSlicer's GitHub releases page, taking the current stable release.
2. You need 2.4.0 or later: that release added the CC2 ([OrcaSlicer #17570](https://github.com/OrcaSlicer/OrcaSlicer/issues/17570)).
3. Install with defaults. Don't sign in to any cloud account: presets stay local and go to Git.

## Baseline config

**1 · Printer.** Run the setup wizard, choose Elegoo, then Centauri Carbon 2 with the 0.4 mm nozzle. Tick the Elegoo filament profiles you own.

**2 · Printer connection.** Click the Wi-Fi icon next to the printer name. Host type Elegoo Link, hostname `printer.lan`, API key = the access code from your password manager. Click Test (Part 1, step 7).

**3 · Filament presets.** One per real filament, named exactly as the filament in Spoolman, so every tool agrees:

1. Pick the closest system preset, for example Elegoo PETG.
2. Set the filament cost (per kg, in your currency) and density to match Spoolman, so slicer cost estimates line up.
3. Save as a user preset named like `Elegoo Rapid PETG Black`. Never overwrite a system preset.

L3 · Slicer skills uses the same naming.

**4 · Process presets.** Save four user presets from the CC2 0.20 mm standard profile, using the values in L3 · Slicer skills:

| Preset | Layer | Walls | Top layers | Infill |
| --- | --- | --- | --- | --- |
| `CC2 0.4 · Draft` | 0.28 mm | 2 | 4 | 10% gyroid |
| `CC2 0.4 · Standard` | 0.20 mm | 3 | 5 | 15% gyroid |
| `CC2 0.4 · Strong` | 0.20 mm | 5 | 5 | 35% gyroid |
| `CC2 0.4 · Fine` | 0.12 mm | 3 | 7 | 15% gyroid |

**5 · Back up.** File → Export → Export Preset Bundle, save it to `slicer-profiles/orcaslicer/` in the models repo, then commit and push.

## First session (about 45 minutes)

1. Open a model's `export/*.3mf` from the models repo.
2. Pick the printer, a filament preset and `CC2 0.4 · Standard`.
3. Orient it: the largest flat face down, with loads running along the layers.
4. Click Slice. Drag the layer slider in Preview to check the first layer and any overhangs.
5. Read the estimate: grams, time and cost. Check Spoolman has enough on that spool.
6. Save the project to `print/orcaslicer/` in the model folder.
7. Click Print, then send to the printer. Watch it start in Spooler v2.
8. Close the Device tab once the print has started, to free the MQTT slot.
9. Then work through the calibration order in L3 · Slicer skills for each new filament.

## Daily use

1. Open the model's `export/*.3mf` (or the saved project).
2. Choose filament and process presets; adjust per part with modifiers, not by editing the preset.
3. Slice, check the preview, save the project, send.
4. After any preset change, export the bundle and commit it.

## Go deeper

- L3 · Slicer skills: settings, model preparation and calibration.
- [OrcaSlicer wiki](https://www.orcaslicer.com/wiki): every setting explained.
- Part 6: let Claude compare settings with orca-mcp.
