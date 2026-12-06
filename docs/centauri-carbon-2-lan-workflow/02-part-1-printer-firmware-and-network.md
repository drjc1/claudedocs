# Part 1 · Printer, firmware and network

Phase 0 puts the printer on Wi-Fi in LAN Only Mode, on a reserved IP from the Pi-hole, with no default gateway. It can then reach everything on the LAN and nothing on the internet. Allow about 1 hour, on stock firmware.

## Example network

This guide assumes a network like the one below. Swap in your own devices and addresses wherever a placeholder appears.

| Role | Device | Address |
| --- | --- | --- |
| Internet gateway | Your ISP router | Default route for the LAN |
| DHCP and DNS | Pi-hole on a Raspberry Pi | `<pihole-ip>` |
| LAN | Flat subnet, local domain `lan` | `<lan-subnet>` |
| Docker host | `docker-host`, Ubuntu Server | `<docker-host-ip>` |
| Workstation | Your computer | DHCP |

With no separate firewall yet, the Pi-hole does both jobs here: it reserves the printer's address and withholds its gateway. If you later build OPNsense, move the block to a firewall rule (step 10).

## Before you start

- Printer unboxed, levelled and through Elegoo's first-run calibration.
- Wi-Fi name and password to hand.
- Admin login for the Pi-hole web interface.
- OrcaSlicer 2.4.0 or later and ElegooSlicer installed on your workstation.
- An item in your password manager called "CC2 access code", ready for step 6.

## Step 1 · Update the firmware first

1. Connect the printer to Wi-Fi with internet access (step 2 covers the band choice).
2. On the touchscreen, open Settings and install the newest firmware it offers.
3. Note the version number for the Documentation entry.

Do this before step 4. Once the gateway is withheld, the printer can't download updates.

## Step 2 · Join Wi-Fi

The CC2 supports 2.4 GHz and 5 GHz. Elegoo suggests 2.4 GHz at range and 5 GHz near the access point ([openelab summary of Elegoo's guide](https://openelab.io/nl/blogs/learn/how-to-connect-elegoo-slicer-to-your-printer)). Stock firmware has no Ethernet port.

1. Join the house Wi-Fi from the touchscreen.
2. In the Pi-hole admin, open Settings → DHCP and find the printer's new lease under the active leases. Copy its MAC address.

## Step 3 · Reserve an IP on the Pi-hole

1. In Settings → DHCP, check the DHCP range and pick a free address outside it for `<printer-ip>`. Ping it first to make sure nothing answers.
2. Under Static DHCP configuration, add one line. The format is MAC, optional tag, IP, hostname ([Pi-hole DHCP settings help](https://pihole.maxpaper.duckdns.org/admin/settings/dhcp)):

```text
aa:bb:cc:dd:ee:ff,set:nogw,<printer-ip>,printer
```

3. Replace the MAC and IP with yours, then save.

The `set:nogw` tag does nothing yet; step 4 uses it.

## Step 4 · Withhold the gateway from the printer

A host with no default route can talk to its own subnet but can't reach the internet. Pi-hole v6 takes extra dnsmasq settings in `misc.dnsmasq_lines` ([Pi-hole forum](https://discourse.pi-hole.net/t/etc-dnsmasq-d-is-disabled-after-upgrading-to-v6/76059)).

1. Open Settings → All settings → Miscellaneous.
2. In `misc.dnsmasq_lines`, add this line:

```text
dhcp-option=tag:nogw,option:router
```

3. Save. The Pi-hole restarts its DNS and DHCP service.
4. Restart the printer so it takes a fresh lease.
5. Check the line landed, over SSH on the Pi-hole:

```bash
sudo grep nogw /etc/pihole/dnsmasq.conf
```

An option with no value sends an empty router list to tagged hosts. Every other device keeps its normal gateway.

**To undo it temporarily** (firmware updates, a COSMOS online install): remove `set:nogw,` from the printer's static line, save, restart the printer, then put it back afterwards.

## Step 5 · Add local DNS names

1. In Pi-hole, open Local DNS → DNS Records.
2. Add `printer.lan` → `<printer-ip>`.
3. Add `docker-host.lan` → `<docker-host-ip>` if it isn't there.
4. On your workstation, check both resolve:

```powershell
nslookup printer.lan <pihole-ip>
nslookup docker-host.lan <pihole-ip>
```

The rest of this guide uses these names. If a name won't resolve, use the IP instead. Avoid a `.local` domain: it can clash with mDNS on some clients.

## Step 6 · Turn on LAN Only Mode

1. On the touchscreen: Settings → LAN Only → Enable.
2. The same screen shows the printer's IP and an access code ([OctoEverywhere](https://help.octoeverywhere.com/knowledge-base/elegoo/how-to-find-your-elegoo-centauri-2-access-code)). Spooler v2's README places the code under Settings → Network, so check there if it's missing ([Spooler v2](https://github.com/tharje/spooler-v2)).
3. Save the code in your password manager. Never put it in a doc, chat or Git.

LAN Only Mode turns off Elegoo's cloud app. Local tools such as elegoo-homeassistant work only in this mode.

## Step 7 · Connect OrcaSlicer

OrcaSlicer 2.4.0 added the CC2 ([OrcaSlicer #17570](https://github.com/OrcaSlicer/OrcaSlicer/issues/17570)).

1. In OrcaSlicer, add the Elegoo Centauri Carbon 2 printer profile from the printer wizard.
2. Click the Wi-Fi icon next to the printer name.
3. Set host type to Elegoo Link, hostname to `printer.lan`, and API key to the access code.
4. Click Test. It should connect.
5. Slice a 20 mm calibration cube in PLA and send it from the Device tab.

An HTTP 401 error means the access code is wrong or LAN Only Mode is off ([OrcaSlicer #13550](https://github.com/OrcaSlicer/OrcaSlicer/issues/13550)).

## Step 8 · Connect ElegooSlicer

ElegooSlicer's LAN guide needs version 1.2.0.17 or later, with the printer found automatically or added by IP ([openelab](https://openelab.io/sv/blogs/learn/how-to-connect-elegoo-slicer-to-your-printer)).

1. Open ElegooSlicer and add the Centauri Carbon 2 Combo.
2. If it isn't found automatically, add it by IP.
3. Send the same test cube.
4. Close ElegooSlicer's device page when done. Part 3 explains why only one slicer stays connected.

## Step 9 · Record it in your inventory (optional)

If you keep a network inventory such as NetBox, add the printer as a device: manufacturer Elegoo, device type Centauri Carbon 2 Combo, the IP and MAC, and the ports below as services.

## Step 10 · Later: move the block to OPNsense

Once OPNsense is the gateway and DHCP server:

1. Create a host alias `printer` with the printer's IP.
2. Add a LAN rule blocking `printer` to any non-LAN destination, with logging on. Place it above the default allow rule.
3. Recreate the reservation in OPNsense, then remove the Pi-hole static line and the `dnsmasq_lines` entry.

## Ports the printer uses

| Port | Service | Firmware | Used by |
| --- | --- | --- | --- |
| 1883 | MQTT broker | Stock | Spooler v2, Home Assistant, slicers |
| 9001 | MQTT over WebSocket | Stock | Older direct-connect tools |
| 80 | HTTP G-code upload | Stock | Slicers, elegoo-printer-proxy |
| 8080 | Camera stream | Stock | Spooler v2, Home Assistant |
| 8081 | CC2 Control web UI | Community | Browser |
| 7125 | Moonraker API (COSMOS) or Moonraker-compatible API (community) | COSMOS, community | Slicers |

Sources: [elegoo-homeassistant README](https://github.com/danielcherubini/elegoo-homeassistant), [elegoo-printer-proxy](https://github.com/lantern-eight/elegoo-printer-proxy), [CC2 Control API](https://github.com/Neme77/centauri-carbon-2-community/blob/develop/cc2-control/docs/API.md).

## Firmware paths

States below are as at the time of writing; check each project before you choose.

| Path | State | What it adds | Cost |
| --- | --- | --- | --- |
| Stock Elegoo | Use now | Nothing extra. Every stock-side tool in this guide supports it. | Total filament only, no object exclusion, no Ethernet. |
| [OpenCentauri COSMOS](https://docs.opencentauri.cc/klipper-conversion/cosmos/cosmos/) | CC2 supported since 26.10.0; 26.11.0 was the latest checked. Decide after phase 1. | Klipper/Kalico, Moonraker, calibration and bed mesh views, input shaper data, adaptive meshing, CANVAS lanes `CANVAS_1` to `CANVAS_4` as `T0` to `T3`. | CANVAS support is newer and less tested. The docs say no RFID, buzzer or eject; the release notes add RFID through OpenRFID. Replaces the stock MQTT tools. |
| [Community firmware (Neme77)](https://github.com/Neme77/centauri-carbon-2-community) | Active. Universal 07 on Elegoo 02.01.01.13, CC2 Control 1.2.31 when checked. | Root SSH, CC2 Control on :8081, object exclusion, saved meshes, Spoolman sync, RTL8153 USB Ethernet. | Modified stock firmware with frequent releases. Not planned: COSMOS covers more of the goal. |

The plan is stock firmware through phase 1, then a COSMOS decision before any Home Assistant work.

## COSMOS trial (after phase 1)

From the [COSMOS install guide, CC2 / C2 tab](https://docs.opencentauri.cc/klipper-conversion/cosmos/install/#__tabbed_1_2). Use the offline method, so the printer keeps its gateway withheld.

**Prepare**

1. Read the current COSMOS changelog. Some releases include migration steps.
2. Export a Spoolman backup and note each spool in each CANVAS slot.
3. Download the latest OpenCentauri installer (`oc-installer.zip`) and the latest COSMOS `update.swu`.
4. Format a USB drive as FAT32. Extract the `install_opencentauri` folder to its root, then copy `update.swu` into that folder.

**Install**

5. Insert the drive. On the printer: Files → Usb Drive → `install_opencentauri`.
6. Touch and hold `IMPORT_ME_DO_NOT_PRINT`, then tap Import.
7. In the installer, pick Install OpenCentauri → Install OpenCentauri From USB.
8. Select Reboot. Do not power off during the first boot: it takes 5 to 10 minutes while the toolhead and bed boards are flashed.
9. Remove the drive once COSMOS has booted. Copy `ELEGOO.txt` from it to your password manager or a NAS. It restores Elegoo cloud access if internal storage is ever erased.

The alternative is the CC2 OTA `.zip.sig` from the [COSMOS releases](https://github.com/OpenCentauri/cosmos/releases), installed from the printer's offline updates menu.

**Set up**

10. Open `http://printer.lan` in a browser. Run `CHECK_CALIBRATION` from Macros, then Calibrate All.
11. Import the COSMOS OrcaSlicer profile for the CC2, required from 26.10.0. Turn on Exclude objects in the Process profile.
12. In OrcaSlicer, set the host type to Moonraker (Klipper), with the printer's address and uploads to `gcodes`.
13. Follow the COSMOS notes in Parts 3, 4 and 5 to move Spoolman and Home Assistant to Moonraker.

**Warnings from the docs**

- Old slicer profiles that call M729 or M8213 trigger an emergency stop. Retire the stock profile.
- Don't install plugins or packages on the printer. The stock mainboard has very limited resources.
- Never flash an official or OpenCentauri patched `.swu` directly. The docs say this skips required downgrades and bricks the printer.
- Going back means Settings → Switch to OC Patched, or `switch-to-oc-patched` over SSH. The docs describe no path back to stock Elegoo firmware.
- Upgrades: Settings → Update COSMOS, or `update-cosmos` over SSH. Read the changelog first.

USB Ethernet under COSMOS isn't documented. Neme77's community firmware is the only confirmed wired option.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Printer keeps its old IP | Lease not renewed, or MAC typo | Check the MAC in the static line, then restart the printer |
| Every device loses internet | `dnsmasq_lines` entry missing its tag | The line must start `dhcp-option=tag:nogw,` |
| OrcaSlicer test returns 401 | Wrong access code or LAN Only off | Re-check both on the printer |
| Slicer can't find the printer | Name not resolving | Use the IP instead of `printer.lan` |

## Done when

- [ ] Printer on the latest firmware, version recorded
- [ ] Reserved IP and `nogw` tag set on the Pi-hole
- [ ] Local DNS names for the printer and docker-host resolve
- [ ] LAN Only Mode on, access code in your password manager
- [ ] Test print sent from OrcaSlicer and from ElegooSlicer
- [ ] Printer recorded in your inventory (optional)
