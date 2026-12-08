# Documentation

This tab is the as-built record: what was actually done, on which machine, and what differed from the guide.

## How entries work

- You send what you did, with screenshots. Claude writes the entry.
- One entry per work session, newest first, under Entries.
- Times are local time. Secrets and your public IP never appear; screenshots are redacted.
- Deviations from the guide are fixed in the guide tabs too, and logged as Guide rows in the Changelog.

## Entry template

```markdown
### YYYY-MM-DD · what was done

**Machine:** docker-host / printer / workstation
**Guide:** Part N · section

**Done**
- HH:MM – step
- HH:MM – step

**Deviations and findings**
- what differed from the guide, and why

**Result**
One line: what works now.

**Guide changes**
- tab and section updated

**Next**
- the next step
```

## Entries

### YYYY-MM-DD · Printer on the LAN (example)

**Machine:** printer, Pi-hole, workstation **Guide:** Part 1 · steps 1 to 7

**Done**

- HH:MM – Updated the firmware from the touchscreen and noted the version.
- HH:MM – Reserved `<printer-ip>` on the Pi-hole with the `nogw` tag.
- HH:MM – Turned on LAN Only Mode and saved the access code in the password manager.
- HH:MM – Sent a calibration cube from OrcaSlicer over Elegoo Link.

**Deviations and findings**

- The access code was under Settings → Network, not the LAN Only screen.

**Result**

The printer prints over the LAN and can't reach the internet.

**Guide changes**

- Part 1, step 6: added where the access code can also appear.

**Next**

- Phase 1: deploy Spoolman and Spooler v2.
