# Home Assistant for the printer

Home Assistant ties the printer, its smart plug, the spools and the workshop sensors together: one dashboard, power control and alerts. This guide covers the printer side only; Part 5 covers installing the integrations and automations.

## Baseline config

1. **Integrations:** Elegoo (or Moonraker on COSMOS) and Spoolman, installed through HACS (Part 5, steps 1 to 3).
2. **Plug:** a metering smart plug rated for the printer, with energy tracking on.
3. **Automations:** idle power-off and low filament (Part 5, step 5).
4. **Dashboard:** the Workshop view (Part 5, step 6).
5. **Phone:** the Home Assistant companion app signed in, so notifications reach you.
6. **Exposure:** only workshop entities exposed to assistants (Part 5, step 7).

## First session (about 30 minutes)

1. Open the Workshop dashboard during a print and find progress, temperatures and the camera.
2. Check the plug's power draw while the bed heats, then again mid-print.
3. Let the print finish and confirm the plug turns off about 10 minutes later.
4. Open Settings → Automations, find the power-off automation, and read its trace from that run.
5. Check the energy used for the print on the plug's energy sensor.

## Daily use

| Situation | Do this |
| --- | --- |
| Starting a print | Switch the plug on from the dashboard; the printer boots in a minute or so |
| Leaving it running | Watch the camera card, or Spooler v2 on the phone |
| Long print overnight | Check spool levels on the dashboard first |
| Power-off didn't happen | Read the automation trace; usually the status text differs |
| Need to stop now | Use the stop button, not the plug, unless it's an emergency |

Cutting power mid-print is for emergencies only; the smoke and thermal extension in Part 5 automates that case.

## Go deeper

- Part 5 for installation, automations and the extensions list.
- Part 6 to let Claude read the workshop state.
