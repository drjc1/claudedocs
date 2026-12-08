# Part 3 · Slicing and print control

Both slicers send jobs straight to the printer, and Spooler v2 runs on docker-host as the always-on dashboard, camera view and Spoolman bridge. Phase 1 covers this tab and Part 4 together. Allow about 2 hours.

## Before you start

- Part 1 done: printer on its reserved IP, LAN Only Mode on, test prints working.
- Spoolman running in its own stack (Part 4, step 1). Spooler will point at it.
- The access code from your password manager.

## The MQTT budget

The printer accepts only a few MQTT clients: ElegooWeb's README says two, elegoo-homeassistant's says four connections including the camera. Plan for two until Part 1's test says otherwise.

| Client | When connected | Slot |
| --- | --- | --- |
| Spooler v2 | Always | 1 |
| Home Assistant (elegoo-homeassistant) | Always, from phase 3 | 2 |
| OrcaSlicer or ElegooSlicer device page | Only while you use it | Borrowed: close it when done |

## Step 1 · Deploy Spooler v2

[Spooler v2](https://github.com/tharje/spooler-v2) (AGPL-3.0) is a local dashboard for the Centauri Carbon 1 and 2: monitoring, camera, notifications and Spoolman tracking, including per CANVAS slot. It installs on a phone as a web app. On Linux it needs `network_mode: host`.

| Port | Purpose |
| --- | --- |
| 8080 | Web UI (HTTP) |
| 8443 | Web UI (HTTPS, self-signed, needed for the phone app) |
| 8765 | WebSocket, browser to backend |
| 8766 | WebSocket over TLS |
| 7912 | Its bundled Spoolman, which this guide replaces with the separate stack |

1. On docker-host, check the ports are free:

```bash
sudo ss -tlnp | grep -E ':(8080|8443|8765|8766)\s'
```

No output means they're free.

2. Create `/opt/stacks/spooler/` and download the project's `docker-compose.yml` from the README into it.
3. Read the file before running it. Pin the image tag instead of `latest`, and note the version in Claude context.
4. Remove the bundled Spoolman service and its volume from the file. The separate Spoolman stack already uses port 7912, and two copies would clash.
5. Start it: `docker compose up -d`, then `docker compose logs -f`.
6. Open `http://docker-host.lan:8080`.
7. In Spooler's settings, set the Spoolman address to `http://docker-host.lan:7912`. Spooler can use an external Spoolman: ElegooWeb's README describes connecting Spooler to its Spoolman endpoint ([ElegooWeb](https://github.com/faab007nl/ElegooWeb)).

If Spooler offers no external Spoolman setting in your version, keep its bundled Spoolman instead. Stop the separate stack, and back up the `spoolman_data` volume.

## Step 2 · Add the printer to Spooler

1. Add a printer of type Centauri Carbon 2.
2. Enter `printer.lan` (or the IP) and the access code as the MQTT password. The printer's broker is on port 1883 ([Spooler v2](https://github.com/tharje/spooler-v2)).
3. Check temperatures and the live camera appear.
4. On your phone, open `https://docker-host.lan:8443`, accept the self-signed certificate, and install the web app from the browser menu.
5. Turn on the notifications you want: print complete, nozzle still hot, spool low. The README marks them as still in testing.

## Step 3 · Set up OrcaSlicer

1. Confirm OrcaSlicer is 2.4.0 or later and the printer connects (Part 1, step 7).
2. Create one filament preset per real filament, named exactly as in Spoolman, for example `Elegoo PETG Black`.
3. Save each model's OrcaSlicer project under `print/orcaslicer/` in its model folder.
4. Close the Device tab after sending a job.

Whether stock OrcaSlicer maps CANVAS slots as well as ElegooSlicer does is still to test. Until it's confirmed, use ElegooSlicer for four-colour jobs.

## Step 4 · Set up ElegooSlicer

ElegooSlicer is Elegoo's fork of OrcaSlicer, adding Elegoo profiles, device control and CANVAS support ([Printago](https://printago.io/blog/elegoo-slicer)). It uses OrcaSlicer's printer, filament and process preset structure ([openelab](https://openelab.io/sv/blogs/learn/how-to-update-elegoo-slicer-safely-on-windows-and-macos)).

1. Confirm the printer connects (Part 1, step 8).
2. Create the same filament presets with the same names as in OrcaSlicer and Spoolman.
3. Save ElegooSlicer projects under `print/elegooslicer/`.

## Step 5 · Back up both slicers' presets

1. In each slicer: File → Export → Export Preset Bundle.
2. Save the bundles to `slicer-profiles/orcaslicer/` and `slicer-profiles/elegooslicer/` in the models repo.
3. Commit and push. Repeat after any preset change and before any slicer update.

## ElegooSlicer and OrcaSlicer side by side

|  | OrcaSlicer | ElegooSlicer |
| --- | --- | --- |
| Use it for | Day-to-day jobs, newest features, calibration | Elegoo's tuned CC2 and CANVAS profiles; four-colour jobs until Orca is tested; the proxy fallback in Part 4 |
| Printer link | Elegoo Link, access code as API key (2.4.0 or later) | Built-in device connection in LAN Only Mode |
| Project files | `print/orcaslicer/` | `print/elegooslicer/` |
| Presets | `slicer-profiles/orcaslicer/` | `slicer-profiles/elegooslicer/` |
| Claude | orca-mcp for headless slicing (Part 6) | No MCP server found |

**Rules for running both**

1. Keep a separate project file per slicer. Pass geometry between them through `export/*.3mf`, not each other's project files.
2. Name filament presets the same in both slicers and in Spoolman.
3. Open only one slicer's device page at a time.
4. Back up both preset folders before updating either slicer.

## On COSMOS

Import the COSMOS CC2 profile, turn on Exclude objects, and set OrcaSlicer's host type to Moonraker (Klipper) with uploads to `gcodes` ([install guide](https://docs.opencentauri.cc/klipper-conversion/cosmos/install/#__tabbed_1_2)). Spooler v2 and ElegooWeb stop working, because they need stock MQTT. The printer's own web UI and Moonraker take over the dashboard role. Whether ElegooSlicer can still connect under COSMOS is untested.

## Alternative bridge: ElegooWeb

[ElegooWeb](https://github.com/faab007nl/ElegooWeb) is a CC2-only Node.js service that also keeps a single MQTT connection. It adds a print queue and scheduling, failure detection, Tapo smart-plug control, Prometheus metrics, and Moonraker, OctoPrint and Spoolman-compatible APIs. Its web UI is on port 8088. The README's Docker example pulls an image from a different account (runnane), so confirm the image source first. Run one bridge, not both.

## Off-site access

None at first. If needed later, reach Spooler through a VPN into the LAN. Never forward printer or Spooler ports from the internet.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Spooler drops off when a slicer connects | MQTT slots full | Close the slicer's device page; record the real limit |
| Spooler UI won't load on 8080 | Port in use on docker-host | Find it with `sudo ss -tlnp`, then move the other service |
| Phone won't install the web app | Plain HTTP | Use port 8443 and accept the certificate |
| Spooler shows no spools | Spoolman address wrong | Test `curl http://docker-host.lan:7912/api/v1/spool` on docker-host |

## Done when

- [ ] Spooler v2 running on docker-host with a pinned tag, pointed at the separate Spoolman
- [ ] Printer connected in Spooler, camera live, phone app installed
- [ ] Matching filament presets in both slicers and Spoolman
- [ ] Preset bundles from both slicers committed to the models repo
- [ ] `/opt/stacks/spooler` committed to the private stacks repo
