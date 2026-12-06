# Spoolman

Spoolman is the record of every spool you own and how many grams are left. Spooler v2 writes usage to it after each print, Home Assistant reads it for alerts, and Claude can query it through spoolman-mcp. Deployment is in Part 4; this guide covers setting it up and using it.

## How Spoolman thinks

| Level | What it is | Example |
| --- | --- | --- |
| Vendor | The brand | Elegoo |
| Filament | A product: material, colour, density, diameter, price per spool | Elegoo Rapid PETG Black |
| Spool | One physical roll of a filament, with its own remaining weight | Spool #7, 1 kg, opened last week |

Slicers and Spooler match on the filament name, so keep it identical everywhere.

## Baseline config

1. Open `http://docker-host.lan:7912` and set your currency in Settings.
2. Add locations: Dry box, Shelf, CANVAS, Printer.
3. Add every vendor, then every filament, importing from SpoolmanDB where it has a match.
4. Add each spool: filament, net weight, price, purchase date, location.
5. Weigh one empty spool per brand and enter it as the spool weight, so weighing a part-used spool gives the true remainder.
6. Print a QR label for every spool (Part 4, step 3).

## First session (about 30 minutes)

1. Enter two spools you own, start to finish.
2. Print their labels and stick them on.
3. Scan one label with your phone; it should open that spool.
4. Put one on a kitchen scale and update its remaining weight from the measurement.
5. Ask Claude (with spoolman-mcp): "List my spools with less than 300 g left."

## Daily use

| When | Do this |
| --- | --- |
| New spool arrives | Add it, print its label, set location to Dry box |
| Loading into CANVAS | Move it to CANVAS, link the slot in Spooler v2 |
| After a print | Glance at the deduction; it should be close to the slicer's estimate |
| Monthly | Weigh one open spool and correct it if it has drifted |
| Spool empty | Archive it rather than deleting it, so its history stays |

## Go deeper

- Part 4 for deployment, the per-slot tracking paths and backups.
- [Spoolman README](https://raw.githubusercontent.com/Donkie/Spoolman/master/README.md) for features and integrations.
