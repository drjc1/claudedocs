# Task checklist

One list in your task app holds every task. Each line ends in its tag: #p0 to #p6 for build phases, #s0 to #s7 for learning stages, #ops and #maint for recurring tasks.

## How to load it

1. Create a list in your task app called CC2 workflow.
2. Copy the block below and paste it into the list. Most task apps (TickTick, Todoist and others) make one task per line from a paste and turn `#p0` into tags.
3. Paste the step lists into each multi-step task's description.
4. Add the recurring tasks by hand, using the Repeat table.

## Task list

```text
Update CC2 firmware and record the version #p0
Join Wi-Fi and turn on LAN Only Mode #p0
Save the access code in your password manager #p0
Reserve the printer's IP and hostname #p0
Withhold the printer's gateway on the Pi-hole #p0
Add local DNS names for the printer and docker-host #p0
Add the printer in OrcaSlicer 2.4+ (Elegoo Link) and send a test print #p0
Add the printer in ElegooSlicer and send a test print #p0
Test how many MQTT clients the printer accepts #p0
Check docker-host ports 8080 8443 8765 7912 are free #p1
Deploy Spoolman in its own stack #p1
Deploy Spooler v2 with a pinned tag #p1
Connect the printer in Spooler and check the camera #p1
Import the Spoolman catalogue #p1
Enter every spool with price and empty weight #p1
Print and stick QR labels on all spools #p1
Test a one-colour print deducts the right grams #p1
Add Spooler volumes to docker-host backups #p1
Check docker-host ports 3000, 222 and 3214 are free #p2
Deploy Forgejo and create the models repo #p2
Add .gitattributes LFS rules #p2
Create the folder layout, model.yaml template and slicer-profiles folder #p2
Create the working copy at /srv/models #p2
Deploy Valkey for Manyfold #p2
Deploy Manyfold with a read-only library #p2
Set up the refresh timer #p2
Push a test model and confirm it in Manyfold #p2
Push /opt/stacks to the homelab-stacks repo #p2
Install elegoo-homeassistant #p3
Install spoolman-homeassistant #p3
Add the idle power-off automation #p3
Add the low filament notification #p3
Build the workshop dashboard #p3
Link each CANVAS slot to its spool in Spooler #p4
Test a four-colour print deducts per slot #p4
Compare per-slot grams with the slicer estimate #p4
Only if inaccurate: set up the proxy fallback (Part 4) #p4
Pick the first extension to build #p5
Read the COSMOS changelog and back up ELEGOO.txt #p5
Trial COSMOS on the CC2 (Part 1) #p5
Move OrcaSlicer, Spoolman and Home Assistant to Moonraker #p5
Install OpenSCAD, FreeCAD and orca-mcp servers #p6
Commit .mcp.json to the models repo #p6
Add the Spoolman MCP server #p6
Add the Forgejo MCP server with a dedicated claude user #p6
Enable Home Assistant MCP with workshop entities only #p6
Run one Claude design-to-slice test #p6
```

## Step lists

**Deploy Spooler v2 with a pinned tag**

1. Download docker-compose.yml to /opt/stacks/spooler/
2. Read it, then change the image tag from latest to a version
3. docker compose up -d
4. Open http://docker-host.lan:8080

**Withhold the printer's gateway on the Pi-hole**

1. Add the printer's static line with set:nogw in Settings → DHCP
2. Add dhcp-option=tag:nogw,option:router to misc.dnsmasq\_lines
3. Restart the printer
4. Confirm the line is in /etc/pihole/dnsmasq.conf and both slicers still connect

**Test how many MQTT clients the printer accepts**

1. Connect Spooler v2 and confirm live status
2. Add the printer in Home Assistant
3. Open OrcaSlicer's Device tab
4. Note which client drops and record the limit in Claude context

## Learning track tasks

Paste these into the same list. Build tasks already cover installing the apps, the firmware update, and deploying Manyfold, Spoolman and Forgejo, so they aren't repeated here.

```text
Choose printer site with 74 cm clearance and ventilation #s0
Fit a smoke alarm in the print room #s0
Buy tool kit: calipers, flush cutters, deburr tool, IPA, glue stick, gloves #s0
Set up dry box with hygrometer #s0
Unbox CC2 and remove all transit locks #s1
Fit CANVAS bracket, hub, tubes and spool holders #s1
Run full calibration after the firmware update #s1
Print the built-in test file #s1
Print and measure a 20 mm calibration cube #s1
Print a Benchy #s1
Print the first four-colour model #s1
Print one useful part #s1
Test whether stock Orca drives CANVAS slot mapping #s1
Write the first Documentation entry #s1
Read every OrcaSlicer settings group with the wiki open #s2
Calibrate PLA: full suite #s2
Calibrate PETG: full suite #s2
Save Draft, Standard, Strong and Fine process presets #s2
Commit tuned profiles to slicer-profiles and tag them #s2
Calibrate and print ASA #s3
Print TPU using Elegoo's TPU procedure #s3
Print test bracket in PLA, PETG, ASA and TPU, log results #s3
Print spool adapters for 73 mm spools #s3
Install BOSL2 #s4
Complete ten OpenSCAD exercises #s4
Print and fit the rack blank #s4
Design and fit a device tray or cage #s4
Model a fully constrained, spreadsheet-driven FreeCAD part #s5
Design and print a three-part assembly #s5
Commit all CAD source to the models repo #s5
File downloaded models with source URL and licence #s6
Print QR labels for every spool #s6
Trace one part end to end #s6
Print a nylon-CF or PC functional part #s7
Use inserts, captive nuts and pause-at-layer in one design #s7
Print with a second-material support interface #s7
Run adaptive PA and VFA calibration #s7
Capstone 1: rack set #s7
Capstone 2: pick one from L6 #s7
Capstone 3: pick another from L6 #s7
Publish one parametric design #s7
Trial the YouTube shortlist and set verdicts #s7
```

**Unbox CC2 and remove all transit locks**

```text
Check the box for damage and photograph it
Remove every transit screw, tie and foam block per the quick-start sheet
Check belts are tight and rods are clean
Keep the box and packing
```

**Calibrate PLA (and PETG): full suite**

```text
Temperature tower
Flow rate pass 1
Flow rate pass 2
Pressure advance pattern
Retraction test
Max volumetric speed
Tolerance test
Save to filament preset and log numbers in Documentation
```

**Print and fit the rack blank**

```text
Measure your rails' hole spacing
Render rack_blank.scad for 1U
Print a fit slice in PLA
Adjust and print both halves in ASA
Join halves and fit in the rack
```

## Recurring tasks

| Task | Repeat | Tag |
| --- | --- | --- |
| Check for Spooler, proxy and firmware updates; log any upgrade | Monthly, first Saturday | #ops |
| Weigh one open spool and compare with Spoolman | Monthly | #ops |
| Test a restore of the Spoolman volume | Quarterly | #ops |
| Wipe the build plate with IPA | Every 3 days while printing | #maint |
| Wash plate, empty purge chute, check PTFE tubes | Weekly | #maint |
| Check dry box hygrometer; dry or swap silica | Fortnightly | #maint |
| Clean fans, check belts, wipe XY rods, vacuum chamber | Monthly | #maint |
| Back up Manyfold config and Spoolman data | Monthly | #maint |
| Inspect CANVAS feeders and cutter; re-run calibration; check firmware and slicer updates | Every 3 months | #maint |

## Task counts

| Phase | Tasks |
| --- | --- |
| p0 | 9 |
| p1 | 9 |
| p2 | 10 |
| p3 | 5 |
| p4 | 4 |
| p5 | 4 |
| p6 | 6 |
| s0 | 4 |
| s1 | 10 |
| s2 | 5 |
| s3 | 4 |
| s4 | 4 |
| s5 | 3 |
| s6 | 3 |
| s7 | 9 |
| Total | 89 (47 build, 42 learning), plus 9 recurring |
