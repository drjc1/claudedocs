# Full workflow

The goal is to run an Elegoo Centauri Carbon 2 Combo on a fully open-source, LAN-only stack: Git-backed model library, OrcaSlicer, one local print bridge, Spoolman and Home Assistant. No camera frame, G-code file or telemetry leaves the house. The one exception is the model library, which lives on GitLab.com until a self-hosted GitLab takes over and GitLab.com becomes its backup.

This guide grew out of an earlier planning chat. Checked against current sources when it was written, one of that chat's claims was wrong and one limit was missing:

- **cc2-dash and atelier-cc2 could not be found.** The real alternatives are [Spooler v2](https://github.com/tharje/spooler-v2) and [ElegooWeb](https://github.com/faab007nl/ElegooWeb).
- **The CC2's MQTT broker has a small client limit.** The [elegoo-homeassistant README](https://github.com/danielcherubini/elegoo-homeassistant) says these printers often allow 4 simultaneous connections, with the camera using one. ElegooWeb's docs say the CC2 accepts only two MQTT clients. The design plans for two.

The planning chat was right about COSMOS. COSMOS 26.10.0 added the Centauri Carbon 2 and Centauri 2 families ([COSMOS docs](https://docs.opencentauri.cc/klipper-conversion/cosmos/cosmos/)). It is this guide's planned firmware trial once the stock stack is proven (Part 1).

## How it works

&#91;embedded content: workflow architecture · 7 services, one LAN\]

Models live in Git and show in Manyfold. OrcaSlicer opens them and sends G-code to the printer over the LAN. Spooler v2 holds the main MQTT connection and takes grams off spools in Spoolman. Home Assistant reads the printer directly and spool weights from Spoolman. Spooler v2 also records which CANVAS slot each gram came from.

## Design decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Printer firmware | Stock Elegoo, LAN Only Mode on | No flashing risk. Spooler v2, elegoo-homeassistant and OrcaSlicer all work on it. Decide on COSMOS after phase 1, before the Home Assistant work. COSMOS replaces Spooler v2 and the Elegoo integration, so building on them first means doing that work twice (Part 1). |
| Network | Pi-hole DHCP reservation with no gateway now; an OPNsense alias and block rule once OPNsense is built | The Pi-hole already serves DHCP and the ISP router can't do per-host rules. A host with no gateway reaches the LAN but not the internet (Part 1). |
| Print bridge | Spooler v2 (Docker) as the one always-on MQTT client | The printer may accept only two MQTT clients. Spooler v2 takes one and Home Assistant the other. |
| Filament inventory | Spoolman in its own Compose stack on port 7912, with Spooler v2 pointed at it | One database for every spool, which outlives Spooler v2 if COSMOS replaces it. Check that Spooler accepts an external Spoolman URL. Home Assistant reads it through the Spoolman integration. |
| Per-slot CANVAS tracking | Spooler v2, with each CANVAS slot linked to a spool | Spooler v2 tracks usage per tray and deducts it from the linked spool. The G-code capture proxy is only a fallback. |
| Model library | A private GitLab.com repo now, a self-hosted GitLab later with GitLab.com as its push mirror; Manyfold reads a working copy | Git keeps history and diffs. GitLab.com needs nothing deployed today, and the later move keeps an off-site copy for free. Manyfold gives a 3D browser without moving files into its own store (Part 2). |
| Downloaded models | A self-hosted 3MF converter on docker-host turns them into ElegooSlicer CC2 projects; kept outside Git in Manyfold's Downloads library | Third-party files stay out of the 10 GiB repo, and a MakerWorld or Printables file becomes a CANVAS-mapped project in one step. A model you start editing gets adopted into Git (Part 2, step 5b). |
| Slicer | OrcaSlicer and ElegooSlicer side by side, either per job | OrcaSlicer for features and Claude's slicing server; ElegooSlicer for Elegoo's CC2 and CANVAS profiles. Separate project files and shared filament names keep them interchangeable (Part 3). |
| Docker host | An existing Docker host now (`docker-host` in this guide), a Proxmox cluster later | Use the box that is running today. Compose files make the later move a copy and restart. |
| Stack config | Every Compose file and an .env.example in one Git repo; secrets only in .env and your password manager; image tags pinned; Diun for update alerts | A rebuild or the Proxmox move becomes a clone and up. Pinned tags stop a surprise upgrade mid-print. The linuxserver docs recommend Diun over auto-updaters. |
| Off-site access | None at first, then an existing VPN if needed | Keeps the attack surface at zero while the printer is new. |
| Home Assistant | elegoo-homeassistant (HACS) plus spoolman-homeassistant | Both are local-only. Together they give printer entities, camera and per-spool weights. |
| CAD tools | Any app: OpenSCAD, FreeCAD, SolidCraft, Tinkercad for learning. Source per tool, STEP and 3MF exports beside it | Neutral exports and a model.yaml mean switching tools needs no restructure (Part 2). |
| Claude access | Claude Code on your workstation with an MCP server per layer, set up as each phase lands; project .mcp.json in the models repo | Claude can design, file, slice and check filament with you, all over the LAN (Part 6). |

## Phases

Efforts are estimates. Each phase has its own walkthrough tab. Phase 2 needs no printer, so build it while waiting for delivery.

1. **Phase 0 · Printer on the LAN** (Part 1, about 1 hour). Unbox, update firmware, turn on LAN Only Mode, reserve an IP, set firewall rules. Done when: OrcaSlicer sends a test print over the LAN with the printer blocked from the internet.
2. **Phase 1 · Bridge and Spoolman** (Part 3 and Part 4, about 2 hours). Deploy Spoolman in its own stack on docker-host, then Spooler v2 pointed at it. Load the spools you own. Done when: a finished single-colour print takes the right grams off its spool in Spoolman.
3. **Phase 2 · Model library** (Part 2, about 2 hours). Create a private models repo on GitLab.com, deploy Manyfold, and point Manyfold at docker-host's working copy. Done when: a `git push` of a new model shows up in Manyfold after a scan. The move to a self-hosted GitLab comes later (Part 2, step 8).
4. **Phase 3 · Home Assistant** (Part 5, about 2 hours once Home Assistant is built). Install both HACS integrations, build the workshop dashboard, add the idle power-off automation. Done when: printer and spool entities show on the dashboard and the smart plug turns off after a cooled-down print.
5. **Phase 4 · Per-slot CANVAS tracking** (Part 4, about 1 hour). Link each CANVAS slot to its spool in Spooler v2 and check a four-colour print against the slicer's estimate. On COSMOS, the lanes are Klipper tools T0 to T3 instead. Done when: a four-colour print takes the right grams off each of the four spools.
6. **Phase 5 · Extensions** (Part 5, open-ended). Air quality and exhaust, smoke and thermal cut-off, local failure detection, NFC spool tags, cost ledger. Done when: each extension you pick has its own Documentation entry.
7. **Phase 6 · Claude-ready** (Part 6, about 2 hours, then a step per phase). Install the CAD and slicer MCP servers now; add Spoolman, GitLab and Home Assistant servers as each service goes live. Done when: Claude designs, exports and slices one test part end to end.

## Limits and gotchas

- **MQTT client slots.** Count every direct connection: the bridge, OrcaSlicer's Device tab, Home Assistant and the camera. The printer may allow only two MQTT clients, and an extra client can knock an existing one off. Test the real limit in phase 0. A Spooler v2 pull request ([#79](https://github.com/tharje/spooler-v2/pull/79)) proposes republishing to your own broker so everything else connects downstream; its status is unchecked.
- **Cloud mode breaks the local integrations.** elegoo-homeassistant supports LAN Only Mode only. Using the Elegoo Matrix app means turning LAN Only off ([Elegoo wiki](https://wiki.elegoo.com/centauri-carbon-2-combo/how-to-control-cc2c-via-matrix)).
- **Stock firmware reports total filament only.** Spooler v2 works out per-slot use from tray changes. The G-code capture proxy is a fallback that only covers ElegooSlicer ([SPOOLMAN.md](https://github.com/danielcherubini/elegoo-homeassistant/blob/main/SPOOLMAN.md)).
- **COSMOS replaces the stock MQTT stack.** Spooler v2, elegoo-homeassistant and elegoo-printer-proxy target stock firmware. On COSMOS, Moonraker takes their place for OrcaSlicer, Spoolman and Home Assistant. Plan the switch as a migration, not an add-on.
- **Third-party tools are young.** Spooler v2, the proxy and community firmware are hobby projects with frequent releases. Pin image tags and log each upgrade.
- **Port clash on the Docker host.** Spooler v2 uses host networking on Linux, so its ports bind directly on docker-host. Check nothing else uses 8080, 8443, 8765, 8766 or 7912 before deploying.

Printer and printing limits (detail in the Learning track):

- **Bed versus rack width.** The bed is 256 × 256 mm and a 19-inch panel is 482.6 mm wide. Print 19-inch faceplates as two halves joined with M4 bolts or a lock pin.
- **Spool hubs.** CANVAS takes spools with a 55 mm centre hole. Spools with a 73 mm hole need a printed adapter.
- **Hotend parts.** CC2 and original Centauri Carbon hotends are not interchangeable. Only buy parts listed for the CC2.
- **Firmware branches.** The open-frame Centauri 2 uses a different firmware branch. Never flash a file that isn't marked Centauri Carbon 2.
- **Warranty.** Check your retailer's terms: hotend, extruder and printer base often carry different periods. Nozzles, plates, heaters and thermistors are consumables.
- **Heat.** PLA softens in a hot car or shed. Anything that lives in a roof space, shed or warm rack should be PETG or ASA.
- **Fumes.** ABS and ASA give off styrene and fine particles. Print them only where the exhaust goes outdoors or the room is ventilated.
- **Multicolour waste.** Every colour change purges filament. Small multicolour parts can waste more plastic than the part weighs.

## Sources

- [elegoo-homeassistant](https://github.com/danielcherubini/elegoo-homeassistant) and its [SPOOLMAN.md](https://github.com/danielcherubini/elegoo-homeassistant/blob/main/SPOOLMAN.md)
- [Spooler v2](https://github.com/tharje/spooler-v2), [ElegooWeb](https://github.com/faab007nl/ElegooWeb)
- [CC2 community firmware (Neme77)](https://github.com/Neme77/centauri-carbon-2-community)
- [OpenCentauri COSMOS](https://github.com/OpenCentauri/cosmos)
- [Manyfold](https://github.com/manyfold3d/manyfold), [spoolman-homeassistant](https://github.com/Disane87/spoolman-homeassistant)
- [COSMOS docs](https://docs.opencentauri.cc/klipper-conversion/cosmos/cosmos/) and [COSMOS install guide (CC2 / C2 tab)](https://docs.opencentauri.cc/klipper-conversion/cosmos/install/#__tabbed_1_2)
