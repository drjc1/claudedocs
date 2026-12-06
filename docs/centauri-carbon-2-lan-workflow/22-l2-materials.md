# L2 · Materials and filament

Start on PLA, move to PETG within a month, and make ASA your default for rack gear. Dry everything before you blame the profile. The temperatures below are typical starting ranges; the spool label and your own temperature tower win.

## Material table

| Material | Nozzle °C | Bed °C | Chamber | Dry before use | Best for | Difficulty |
| --- | --- | --- | --- | --- | --- | --- |
| PLA (basic, matte, high-speed) | 200–220 | 55–60 | Grille open | 50 °C, 4–6 h | Prototypes, indoor parts, multicolour | Easy |
| Silk PLA | 210–230 | 55–60 | Grille open | 50 °C, 4–6 h | Display pieces. Weaker layer bonds | Easy |
| PETG | 230–250 | 70–80 | Grille open | 65 °C, 6 h | Functional indoor parts, brackets, clips | Moderate: strings, bonds hard to PEI |
| TPU 95A | 220–240 | 40–60 | Open | 55 °C, 8 h | Feet, gaskets, bumpers, cable grommets | Moderate: print slowly, own load path |
| ASA | 240–260 | 90–100 | Closed, warm | 80 °C, 4–6 h | Outdoor, UV, warm racks, roof space | Moderate: warps, fumes |
| ABS | 240–260 | 95–105 | Closed, warm | 80 °C, 4–6 h | Heat-resistant parts, acetone smoothing | Moderate: warps, fumes |
| PLA-CF | 210–230 | 55–60 | Grille open | 55 °C, 6 h | Stiff, matte parts | Easy, abrasive |
| PETG-CF | 240–260 | 70–80 | Grille open | 65 °C, 6 h | Stiff functional parts, less stringing than PETG | Moderate, abrasive |
| PA-CF or PAHT-CF (nylon) | 260–290 | 80–100 | Closed, warm | 80–90 °C, 8–12 h | Strongest practical parts: gears, hinges, mounts | Hard: must be bone dry |
| PC | 260–290 | 100–110 | Closed, hot | 80 °C, 6 h | Heat and impact | Hard: stretch goal on this printer |

The hardened nozzle handles the CF blends. Elegoo lists PLA, PETG, TPU, ABS, ASA and PLA-CF as ideal, and PA, PC, PET and CF blends as capable.

## Which one for what

- **Rack faceplates, blanks, cable management:** ASA. PETG is fine if the rack stays cool.
- **Anything in the roof space, shed or car:** ASA. PLA softens around 55 °C.
- **Snap fits and living hinges:** PETG or nylon. PLA cracks.
- **Feet, bumpers, seals:** TPU.
- **Jigs, test fits, prototypes:** PLA. It's cheap and fast, and it fails honestly.
- **Multicolour labels and logos:** PLA. Colour swaps are cleanest in one material.

## The chamber and the grille

The CC2's smart grille vents warm air for PLA and PETG, which stops heat creep and soft corners. For ASA and ABS, keep the lid and door shut and preheat the bed for 10 minutes so the chamber warms. Open the door on PLA only if the slicer or screen asks you to.

## Drying and storage

Humid summers and coastal air are hard on filament. Wet filament pops and hisses at the nozzle, strings badly, prints rough and bonds poorly. PETG, TPU and nylon soak up water fastest.

1. **Store** open spools in a sealed box with silica gel and a hygrometer. Aim for under 20% relative humidity.
2. **Dry** before use with a filament dryer at the temperatures above. A food dehydrator works. A kitchen oven is too uneven for PLA.
3. **Print from dry.** For nylon and TPU, feed straight from the dryer if you can.
4. **Label** each spool. Spoolman (Part 4) holds the open date, dryer runs and location against the spool's QR label.

## Spools and CANVAS

- CANVAS fits spools with a 55 mm centre hole. Spools with a 73 mm hole need a printed adapter.
- RFID-tagged Elegoo spools load their details with a tap. Elegoo's tag format is an open standard, so other brands may adopt it.
- Untagged spools work fine. Enter brand, type and colour on screen when loading, and pick the matching Spoolman spool in Spooler v2.
- TPU has its own procedure on the Elegoo wiki. Plan on feeding it outside CANVAS.

## Buying filament

- Buy from a local specialist or electronics retailer with quick shipping, or from the printer and filament makers' own stores. Elegoo's own spools carry the RFID tags CANVAS reads.
- Compare prices per 1 kg roll with a price tracker, and watch for regular sales.
- Look for a wide range of material families, including CF and GF blends, before you settle on one supplier.
- Buy two spools of a new material, not ten, until it has a tuned profile.

## Done when

- [ ] Dry box with hygrometer set up, reading under 20% RH
- [ ] PLA, PETG and ASA each printed with a tuned profile
- [ ] TPU printed using Elegoo's TPU procedure
- [ ] One test bracket printed in PLA, PETG, ASA and TPU; flex and break results logged
- [ ] A spool adapter printed for any 73 mm-hole spools

## Sources

- [MatterHackers CC2 Combo](https://www.matterhackers.com/r/HJsr9z) (ideal and capable materials)
- [All3DP: CC2 changes](https://all3dp.com/4/we-now-know-more-about-the-elegoo-centauri-carbon-2/) (chamber vents for PLA and PETG; open RFID standard)
- [Elegoo CC2 wiki](https://wiki.elegoo.com/en/centauri-carbon-2-combo) (How to Print TPU)
