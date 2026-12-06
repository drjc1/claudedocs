# Spooler v2

Spooler v2 is the printer's always-on dashboard: live status, camera, notifications, and the link between CANVAS slots and Spoolman spools. It holds the printer's main MQTT connection. Deployment is in Part 3.

## Baseline config

1. **Printer:** added with `printer.lan` and the access code as the MQTT password (Part 3, step 2).
2. **Spoolman:** pointed at `http://docker-host.lan:7912`.
3. **Phone app:** on your phone, open `https://docker-host.lan:8443`, accept the certificate, and install it from the browser menu. Standalone mode needs HTTPS ([Spooler v2](https://github.com/tharje/spooler-v2)).
4. **Notifications:** turn on print complete, nozzle still hot, and spool low or empty. The README marks them as still in testing, so don't rely on them for safety.
5. **Slots:** link each CANVAS slot (A1 to A4) to the spool loaded in it.

## First session (about 20 minutes)

1. Open the dashboard and find the temperatures, progress and camera.
2. Start a small print from OrcaSlicer and follow it on the phone app.
3. When it finishes, open Spoolman and check the grams came off the right spool.

## Daily use

1. **Before a print:** check each slot is linked to the spool really loaded. A wrong link drains the wrong spool.
2. **During:** watch the first layer on the camera, then check in occasionally.
3. **After:** confirm the deduction looks right.
4. **Swapping a spool:** re-link the slot straight away.
5. **Slicers:** close their device pages when not sending, so Spooler keeps its connection.

## Go deeper

- Part 3 for deployment, ports and the MQTT budget.
- [Spooler v2 README](https://github.com/tharje/spooler-v2).
