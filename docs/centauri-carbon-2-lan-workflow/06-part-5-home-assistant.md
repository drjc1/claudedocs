# Part 5 · Home Assistant and automations

Phase 3 brings the printer and every spool into Home Assistant. It waits on two things: Home Assistant being built, and the COSMOS decision after phase 1, because COSMOS changes which integration you install. Allow about 2 hours.

## Before you start

- Home Assistant running, on a Proxmox cluster or docker-host, on the same subnet as the printer.
- HACS installed. Follow the HACS documentation for your install type.
- The COSMOS decision made. On stock firmware, follow steps 1 to 6. On COSMOS, follow the COSMOS section instead of steps 1 and 2.
- A metering smart plug for the printer, paired through your Zigbee coordinator.

## Step 1 · Install elegoo-homeassistant (stock firmware)

[elegoo-homeassistant](https://github.com/danielcherubini/elegoo-homeassistant) brings the printer in over LAN Only Mode. Home Assistant and the printer must share a subnet, with port 1883 reachable between them.

1. In HACS, go to Integrations and click +. Search for "Elegoo Printers", click Download, then restart Home Assistant.
2. Go to Settings → Devices & Services → Add integration → Elegoo.
3. Let it discover the printer, or choose to configure manually and enter `printer.lan`.
4. Check Spooler v2 still shows live data. Home Assistant now holds the second MQTT slot.

You get sensors for status, progress, temperatures, layers and Z height, plus the camera, thumbnails, and stop, pause and resume buttons.

## Step 2 · Note the real entity names

1. Open Settings → Devices & Services → Elegoo → the printer device.
2. Write down the entity IDs for print status, nozzle temperature, bed temperature and the camera in the Documentation entry.
3. Replace the placeholders in the automations below with them.

SPOOLMAN.md names `sensor.centauri_carbon_2_print_status` as the status sensor ([SPOOLMAN.md](https://github.com/danielcherubini/elegoo-homeassistant/blob/main/SPOOLMAN.md)). Confirm it matches yours.

## Step 3 · Install spoolman-homeassistant

[spoolman-homeassistant](https://github.com/Disane87/spoolman-homeassistant) brings each spool in as a sensor.

1. In HACS, add a custom repository: `https://github.com/Disane87/spoolman-homeassistant`, category Integration.
2. Download it and restart Home Assistant.
3. Add the Spoolman integration with the URL `http://docker-host.lan:7912`.
4. Set the info, warning and critical thresholds, for example 250 g, 100 g and 50 g.

Each spool appears as `sensor.spoolman_spool_<id>`. Crossing a threshold fires the event `spoolman_spool_threshold_exceeded`.

## Step 4 · Add the smart plug

1. Check the plug's rating against the printer's rated power on its label. The heated bed is the largest load.
2. Pair the plug and name it `switch.cc2_plug`.
3. Turn on its energy sensor so each print's kWh is recorded.

## Step 5 · Add the automations

Go to Settings → Automations & scenes → Create automation → Edit in YAML, paste each one, and fix the entity names.

**Idle power-off.** Turns off the printer's plug 10 minutes after a finished print, if the nozzle is below 50 °C.

```yaml
alias: CC2 idle power-off
triggers:
  - trigger: state
    entity_id: sensor.centauri_carbon_2_print_status   # named in SPOOLMAN.md
    to: "complete"
    for:
      minutes: 10
conditions:
  - condition: numeric_state
    entity_id: sensor.centauri_carbon_2_nozzle_temp    # placeholder: check the real name
    below: 50
actions:
  - action: switch.turn_off
    target:
      entity_id: switch.cc2_plug                        # placeholder: the metering smart plug
```

If the nozzle is still above 50 °C after 10 minutes, this run does nothing. Add a second trigger on the nozzle dropping below 50 °C, with the status as a condition, if that happens in practice.

**Low filament.** Notifies your phone when a spool crosses a Spoolman threshold.

```yaml
alias: Spool running low
triggers:
  - trigger: event
    event_type: spoolman_spool_threshold_exceeded
actions:
  - action: notify.mobile_app_phone                  # placeholder: your phone's notify service
    data:
      message: "Spool {{ trigger.event.data }} is running low"
```

Test each one: run the power-off automation from its menu with the printer idle, and lower a test spool's weight below a threshold.

## Step 6 · Build the workshop dashboard

Create a dashboard called Workshop with one view:

1. Camera card for the printer camera.
2. Entities card: status, progress, layer, time left.
3. Gauge or history cards for nozzle, bed and chamber temperatures.
4. Entities card for the four CANVAS spools' grams left.
5. Plug power (W) and energy (kWh).
6. Buttons for pause and stop.

## Step 7 · Choose what an assistant may see

Part 6 connects Claude to Home Assistant. Its Device control tools reach only entities you expose to voice assistants ([Home Assistant MCP docs](https://www.home-assistant.io/integrations/mcp%5Fserver/)).

1. Go to Settings → Voice assistants → Expose.
2. Expose only the printer, plug, air quality and spool entities.

## On COSMOS

Skip steps 1 and 2. Install the unofficial Moonraker integration from HACS ([moonraker-home-assistant](https://github.com/marcolivierarsenault/moonraker-home-assistant)):

1. In HACS, search for Moonraker, download it, then restart Home Assistant.
2. Add the Moonraker integration and enter `printer.lan`. Moonraker usually listens on 7125, though some Elegoo Klipper printers serve it on 80 ([raspberry.tips](https://raspberry.tips/en/3d-druck/3d-printer-home-assistant-moonraker)). Try 7125 first.
3. Update the automations and dashboard with the new entity names.

spoolman-homeassistant stays as it is. COSMOS itself has no remote printing or AI failure detection ([COSMOS docs](https://docs.opencentauri.cc/klipper-conversion/cosmos/cosmos/)), so keep failure detection on a self-hosted service.

## Extensions (phase 5)

| Extension | Hardware | Notes |
| --- | --- | --- |
| Air quality and exhaust | Zigbee or ESPHome PM2.5 and VOC sensor, switched inline fan | Fan on at print start for ASA and ABS, off when VOC returns to baseline. |
| Smoke and thermal cut-off | Smoke sensor, metering plug | Home Assistant cuts power and sends a critical alert. Keep a standalone smoke alarm too: automations are not a safety device. |
| Local failure detection | Spare GPU, or ElegooWeb's built-in | Self-hosted Obico or ElegooWeb watch the camera and pause on spaghetti. Each needs a camera connection. |
| NFC spool tags | ESPHome PN532 reader, NTAG215 stickers | Tap a spool to set the active spool. Overlaps CANVAS's own RFID reader. |
| Dry box control | Zigbee temperature and humidity sensor, plug | Ties into a DIY filament dry box. |
| Cost ledger | None | On print complete, log date, model, grams × spool price and kWh × tariff to a CSV or database. |
| Parametric CAD builds | Forgejo Actions runner | On push, render OpenSCAD and commit STL or 3MF to `export/`. |

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Elegoo integration can't connect | LAN Only off, or port 1883 blocked | Check LAN Only on the printer; same subnet as HA |
| Spooler drops when HA connects | MQTT slots full | Close slicer device pages; record the real limit |
| No spool sensors | Wrong Spoolman URL | Use `http://docker-host.lan:7912` and test it with curl |
| Power-off never fires | Status value differs | Check the real state text in Developer tools → States |

## Done when

- [ ] Printer integration installed (Elegoo or Moonraker) and entity names recorded
- [ ] Spoolman integration showing every spool
- [ ] Smart plug paired with energy tracking
- [ ] Idle power-off tested on a real print
- [ ] Low-filament notification received on the phone
- [ ] Workshop dashboard built
- [ ] Only workshop entities exposed to assistants
