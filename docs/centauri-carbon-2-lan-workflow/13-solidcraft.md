# SolidCraft

SolidCraft is open-source parametric CAD built in Rust, with a feature timeline, constrained sketches and a built-in MCP server. Claude can drive it directly, which makes it the quickest route from "describe a part" to a printable file. It is early-stage and not a replacement for mature CAD for production work ([OpenTools](https://opentools.ai/tools/solidcraft)).

## Install

1. On Windows, install it with `winget install bherbruck.SolidCraft`, or from the installer on solidcraft.io ([winget listing](https://winget.ragerworks.com/package/bherbruck.SolidCraft)).
2. It installs the desktop app and `solidcraft-cli`, which runs scripts and the MCP server.
3. Builds aren't code-signed yet, so Windows SmartScreen asks for confirmation on first launch ([PBX Science](https://pbxscience.com/?p=25569)).

## Baseline config

1. **Let Claude drive the open window:** Preferences → Assistant → Agents through MCP → Let AI agents connect ([flaviocopes guide](https://flaviocopes.com/solidcraft/)).
2. **Register the MCP server:** preview with `solidcraft-cli mcp setup --dry-run`, then run it without `--dry-run`. It backs up each config file first.
3. **Limit file access:** the repo's `.mcp.json` passes `--allow-path` set to the models repo (Part 6).
4. **Built-in Assistant:** Ctrl+Shift+A opens it. Its permission menu has Ask, Edits and All; start on Ask.
5. **Agent skills (optional):** SolidCraft's modelling, editing and checking skills can be added to Claude.

## First session: a parametric box (about 45 minutes)

This follows the beginner workflow in the [flaviocopes guide](https://flaviocopes.com/solidcraft/).

1. Copy `_template` to `household/small-box/`.
2. Add named parameters: `L` = 60 mm, `W` = 40 mm, `wall` = 2 mm.
3. Sketch a rectangle centred on the origin, sized `L` by `W`. Finish the sketch.
4. Extrude it 30 mm.
5. Fillet the vertical edges, then shell it from the top face with thickness `wall`.
6. Measure the inside: it should be `L` − 2 × `wall` across.
7. Change `L` to 80 mm and watch the timeline rebuild.
8. Save as `source/solidcraft/small-box.sc`. Export STEP and 3MF to `export/`.
9. Now repeat it with Claude: ask for the same box through the Assistant or Claude Code, then compare.

The CLI can resize without opening the app, for example `solidcraft-cli run --in part.sc --param L="80 mm" --out out.stl --save out.sc`.

## Daily use

1. Give Claude exact millimetre dimensions and named parameters, then check its result with Measure.
2. Keep the `.sc` file as the source of truth; it holds the full timeline.
3. Export STEP and 3MF after every change, and commit them with the `.sc`.

## Go deeper

- [flaviocopes: SolidCraft with AI](https://flaviocopes.com/solidcraft/) for worked examples.
- L4 · CAD and design for design rules that apply in any CAD tool.
