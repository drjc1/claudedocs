# ElegooSlicer

ElegooSlicer is Elegoo's fork of OrcaSlicer, adding Elegoo profiles, device control and CANVAS support ([Printago](https://printago.io/blog/elegoo-slicer)). Use it for four-colour jobs until OrcaSlicer's CANVAS handling is tested, and for the proxy fallback in Part 4.

## Install

1. Download the installer from [ElegooSlicer's GitHub releases](https://github.com/elegoo-repo/ElegooSlicer/releases), taking the current release.
2. LAN printing to the CC2 Combo needs 1.2.0.17 or later ([openelab](https://openelab.io/sv/blogs/learn/how-to-connect-elegoo-slicer-to-your-printer)).
3. It installs alongside OrcaSlicer as a separate app.

## Baseline config

**1 · Printer.** Add the Centauri Carbon 2 Combo with the 0.4 mm nozzle.

**2 · Printer connection.** Let it discover the printer, or add it by IP (Part 1, step 8).

**3 · Filament presets.** Recreate the same filament presets as OrcaSlicer, with the same names as Spoolman. Both slicers use the same preset structure ([openelab](https://openelab.io/sv/blogs/learn/how-to-update-elegoo-slicer-safely-on-windows-and-macos)), so you can try importing OrcaSlicer's bundle first. If imported presets point at profiles ElegooSlicer lacks, recreate them by hand.

**4 · Process presets.** Save the same four presets as in the OrcaSlicer guide, built from ElegooSlicer's CC2 Combo profile.

**5 · Back up.** File → Export → Export Preset Bundle to `slicer-profiles/elegooslicer/`, then commit and push.

## First session: a four-colour print (about 60 minutes)

1. Load four spools into CANVAS slots A1 to A4, and link each slot to its spool in Spooler v2 (Spoolman guide).
2. In ElegooSlicer, sync or set the four slots so their materials and colours match what's loaded.
3. Open a small multi-part model, such as a two-colour label or a keyring.
4. Assign each part to a filament, or paint colours onto faces with the colour-painting tool.
5. Leave the prime tower on. Flushing into infill reuses some of the purge.
6. Slice. Check the preview for colour changes and the purge estimate.
7. Save the project to `print/elegooslicer/`, then send it.
8. Close the device page once the print starts.
9. Afterwards, compare each spool's deduction in Spoolman with the slicer's per-filament estimate.

## Daily use

1. Use ElegooSlicer when a job uses CANVAS; OrcaSlicer for single-colour work.
2. Keep its presets in step with OrcaSlicer's: same names, same values.
3. Back up its preset folder before every update.

## Go deeper

- L3 · Slicer skills: the multimaterial settings (prime tower, flush volumes).
- [Printago's ElegooSlicer guide](https://printago.io/blog/elegoo-slicer).
