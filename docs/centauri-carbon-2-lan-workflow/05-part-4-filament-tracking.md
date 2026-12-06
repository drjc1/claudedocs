# Part 4 · Filament tracking (Spoolman)

Spoolman is the single record of every spool and how many grams are left. It runs in its own stack, so it outlives Spooler v2 if COSMOS replaces it. Exactly one tool writes usage to it for each print.

## Step 1 · Deploy Spoolman on its own

The image is `ghcr.io/donkie/spoolman`. It listens on port 8000 inside the container, usually published as 7912 ([LayerNexus guide](https://peterus.github.io/LayerNexus/integrations/spoolman)). Its data lives at `/home/app/.local/share/spoolman`, and that path must not change ([Spoolman setup guide](https://dev.to/disane/spoolman-your-filament-reel-management-37ha)).

1. Create `/opt/stacks/spoolman/compose.yaml` (set `TZ` to your own time zone name):

```yaml
services:
  spoolman:
    image: ghcr.io/donkie/spoolman:latest   # pin a version once tested
    container_name: spoolman
    environment:
      - TZ=<your/timezone>
    volumes:
      - ./data:/home/app/.local/share/spoolman
    ports:
      - 7912:8000
    restart: unless-stopped
```

2. `docker compose up -d`, then check `docker compose logs`. If it reports a permission error on the data folder, run `sudo chown -R 1000:1000 ./data` and start it again.
3. Test the API from docker-host. An empty list `[]` means it's working:

```bash
curl http://docker-host.lan:7912/api/v1/spool
```

4. Open `http://docker-host.lan:7912` and set your currency in Spoolman's settings.

## Step 2 · Load your filament

1. **Vendors:** add each brand you own.
2. **Filaments:** import definitions from SpoolmanDB rather than typing them, then check density and diameter. Some Spooler builds offer the same import under Settings → Services and data.
3. **Names:** name each filament exactly as in both slicers, for example `Elegoo PETG Black`.
4. **Spools:** add each physical spool with its filament, net weight, price and location.
5. **Empty weight:** weigh one empty spool per brand on a kitchen scale and record it as the spool weight, so weighing a part-used spool gives the true remainder.

## Step 3 · Label every spool

Spoolman prints labels with QR codes for each spool ([Spoolman README](https://raw.githubusercontent.com/Donkie/Spoolman/master/README.md)).

1. Open a spool and choose to print its label.
2. Print on plain label stock and stick it on the spool's side.
3. Scanning it with your phone opens that spool in Spoolman.

## Step 4 · Single-colour tracking (phase 1)

1. In Spooler, assign the loaded spool to the printer.
2. Print something small and note the slicer's gram estimate.
3. After the print, check Spoolman took off about the same amount.
4. Log the difference in Documentation. Within 5 g is good enough.

## Step 5 · Per-slot CANVAS tracking (phase 4)

Spooler v2 tracks usage per tray and deducts it from the spool linked to each slot ([Spooler v2](https://github.com/tharje/spooler-v2)).

1. In Spooler, link each CANVAS slot (A1 to A4) to its spool.
2. Re-link a slot every time you swap a spool. A wrong link takes grams off the wrong spool.
3. Run a four-colour print and compare each spool's deduction with the slicer's per-filament estimate.
4. Log the results in Documentation. Within 5 g per slot is good enough.

## Who deducts usage

| Setup | Writer | Per CANVAS slot | When |
| --- | --- | --- | --- |
| Stock firmware, one spool | Spooler v2, spool assigned to the printer | Not needed | After the print |
| Stock firmware, CANVAS | Spooler v2, each slot linked to a spool | Yes, per tray | When the active tray changes |
| Stock firmware, fallback | elegoo-printer-proxy → Home Assistant automation → Spoolman | Yes, matched by filament name | When the print completes |
| COSMOS | Moonraker `[spoolman]` | One active spool at a time | During the print |
| Community firmware | CC2 Control's built-in Spoolman sync (1.2.22 and later) | Yes | After the print |

Sources: [Spooler v2](https://github.com/tharje/spooler-v2), [Moonraker Spoolman API](https://moonraker.readthedocs.io/en/stable/external_api/integrations/), [SPOOLMAN.md](https://github.com/danielcherubini/elegoo-homeassistant/blob/main/SPOOLMAN.md), [CC2 Control 1.2.22 release](https://github.com/Neme77/centauri-carbon-2-community/releases/tag/CC2-Control-1.2.22-V4.4).

Turn the other writers off when you switch paths. Two writers take the same grams off a spool twice.

## Fallback: per-slot tracking with elegoo-printer-proxy

Use this only if Spooler's per-slot tracking proves inaccurate. Stock firmware reports only total filament used; per-slot grams exist only in the G-code. [elegoo-printer-proxy](https://github.com/lantern-eight/elegoo-printer-proxy) sits between the slicer and the printer and reads each G-code upload.

1. Give the proxy its own LAN IP. The slicer takes an IP but no port, so each printer needs a dedicated proxy address (`ip addr add` on docker-host).
2. Deploy it with Docker Compose, with `PRINTER_IP` and `PRINTER_TYPE` set in its env file.
3. In elegoo-homeassistant's options, set the proxy URL. Per-slot A1 to A4 sensors then appear: grams, length, colour and cost.
4. Point ElegooSlicer at the proxy's IP instead of the printer's.
5. Add the `rest_command`, template sensor, script and three automations from SPOOLMAN.md. They call `spoolman.use_spool_filament` per slot when the print completes.
6. Turn off Spooler v2's own deduction so grams aren't counted twice.

The proxy and SPOOLMAN.md only cover ElegooSlicer. Spools are matched by name: the slicer's filament preset name must equal the Spoolman spool name ([SPOOLMAN.md](https://github.com/danielcherubini/elegoo-homeassistant/blob/main/SPOOLMAN.md)).

## On COSMOS

Moonraker's `[spoolman]` section connects straight to Spoolman ([spoolman-homeassistant README](https://github.com/Disane87/spoolman-homeassistant)), so Spooler and the proxy retire. Moonraker tracks one active spool at a time ([Moonraker docs](https://moonraker.readthedocs.io/en/stable/external_api/integrations/)), so per-lane tracking depends on AFC switching the active spool at each tool change. Test this before relying on it.

## Backups

Spoolman keeps its database in `/opt/stacks/spoolman/data`. Back that folder up nightly with docker-host's other stack data. For a clean copy, stop the container first or use Spoolman's own backup function.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Spoolman won't start | Data folder permissions | `sudo chown -R 1000:1000 ./data` |
| Grams taken twice | Two writers active | Leave only one path in the table on |
| Wrong spool drained | Slot not re-linked after a swap | Re-link in Spooler, then correct the spool's weight |
| Remaining weight drifts | Empty spool weight missing | Weigh the spool and update it |

## Done when

- [ ] Spoolman running in its own stack, API test returns `[]`
- [ ] Every spool entered with price, empty weight and a QR label
- [ ] One-colour print deducts within 5 g
- [ ] Phase 4: four-colour print deducts per slot, with only one writer active
- [ ] Spoolman data in docker-host's backup job
