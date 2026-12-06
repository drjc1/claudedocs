# Claude context (CLAUDE.md)

This tab is the working brief for your copy of this guide. Fill in the blanks in angle brackets, then point Claude at it at the start of any new session. Claude reads it first, then the Changelog and the newest Documentation entry.

## Recovery prompt

```text
This chat continues my living doc "<doc title>" (Centauri Carbon 2 self-hosted, LAN-only workflow):
<doc link>
Read the "Claude context (CLAUDE.md)" tab, then the Changelog and the latest Documentation entry.
Follow the workflow rules in that tab. I'll send what I did, with screenshots.
```

## Who and what

- **Who:** \<your name or handle>, \<your background>. \<Your experience with 3D printing>.
- **Printer:** Elegoo Centauri Carbon 2 Combo (CANVAS four-slot unit).
- **Goal:** Git-backed model library, OrcaSlicer, one local print bridge, Spoolman and Home Assistant, all on the LAN with no cloud.
- **Learning goal:** \<what you want to design and print, and how much time you have>.
- **Preferences:** \<for example: open source and self-hosted over vendor apps; how you like to work from checklists>.
- **Mirror slug:** `<my-guide>`

## The tabs

| Tab | What it holds |
| --- | --- |
| Full workflow | Goal, architecture, design decisions, phases, gotchas |
| Part 1 · Printer, firmware and network | LAN Only Mode, IP, firewall, ports, firmware paths |
| Part 2 · Model library and Git | Forgejo repo, Git LFS, Manyfold |
| Part 3 · Slicing and print control | OrcaSlicer, Spooler v2, ElegooWeb alternative |
| Part 4 · Filament tracking | Spoolman, who deducts usage, per-slot proxy |
| Part 5 · Home Assistant | Integrations, automations, dashboard, extensions |
| Part 6 · Claude and MCP | MCP server per layer, .mcp.json, guardrails |
| App guides | Setup, baseline config and a first session for each of 11 apps |
| Learning track | Printing skills: learning stages S0 to S7, plus lesson tabs L1 to L8 |
| Documentation | As-built entries |
| Task checklist | Tasks to paste into your task app |
| Changelog | Every change, newest first |

## Workflow rules

1. You send what you did, with screenshots; Claude writes the Documentation entry.
2. Every piece of work, decision and guide change gets a Changelog row.
3. Tick the matching Done when box and the task in your task app.
4. When reality differs from the guide, fix it in every tab it appears and log a Guide row.
5. Never put tokens, passwords, the printer access code or your public IP in chat, the doc or Git. Redact screenshots.
6. Mirror: `<my-docs/private>`, folder `docs/<my-guide>/`. Sync only when you ask. Report the short commit id in chat, never in the doc.

## Environment as built

| Item | Value | State |
| --- | --- | --- |
| Printer | Centauri Carbon 2 Combo, stock firmware | \<Arriving / Running> |
| Printer IP and hostname | `<printer-ip>`, `printer` | \<Not set / Set> |
| Docker host | `docker-host`, \<OS> | \<State> |
| LAN | `<lan-subnet>` | \<State> |
| Spooler v2 and Spoolman | docker-host, ports 8080 and 7912 | \<State> |
| Forgejo | docker-host, ports 3000 and 222 | \<State> |
| Manyfold | docker-host, port 3214, with Valkey | \<State> |
| Home Assistant | \<host> | \<State> |
| Slicer | OrcaSlicer, with ElegooSlicer beside it | \<State> |
| DHCP and DNS | Pi-hole, `<pihole-ip>`; gateway \<your router> | \<State> |
| Workstation | \<OS>: slicers, CAD apps, Claude Code | \<State> |
| Secrets | \<your password manager> | \<State> |
| Tasks | \<your task app> | \<State> |
| Doc mirror | `<my-docs>` | \<State> |

## Key decisions

- \<Decision, with the tab that explains it. For example: stock firmware with LAN Only Mode through phase 1, then a COSMOS decision (Part 1).>
- \<Decision>

## Gotchas found so far

- \<Something that differed from the docs, and what to do instead.>

## Where things stand

\<One short paragraph: what is built, what is waiting, what changed last.>

## Next

- [ ] Phase 0: printer on the LAN (Part 1)
- [ ] Phase 1: Spooler v2 and Spoolman on docker-host
- [ ] Phase 2: Forgejo and Manyfold on docker-host (Part 2)

## Open items

- Does the Pi-hole's empty router option keep the printer off the internet in practice? Confirm once it's on the LAN.
- How many MQTT clients does the CC2 really accept: two, or four connections including the camera?
- Does stock OrcaSlicer drive CANVAS slot mapping, or do multicolour jobs stay in ElegooSlicer?
- \<Your own open questions.>
