# Part 6 · Claude and MCP servers

Every layer of the workflow gets an MCP server so Claude can read and change it with you. To keep everything LAN-only, Claude runs on your workstation as Claude Code, which starts these servers locally and reaches docker-host and Home Assistant over the LAN. Allow about 2 hours for the CAD and slicer servers, then a step per service as each goes live.

The commands below assume a Windows workstation with PowerShell. On macOS or Linux, use the same tools with your shell's equivalents.

## Where Claude runs

| Client | How it reaches servers | Fit for LAN-only |
| --- | --- | --- |
| Claude Code on your workstation | Starts servers on the workstation and connects over the LAN | Yes: the main way to work |
| Claude desktop app, local servers | Starts command-based servers on the workstation | Yes. SolidCraft, for example, can connect this way |
| Custom connectors (desktop app or claude.ai) | Connect from Anthropic's cloud, even in the desktop app ([Home Assistant MCP docs](https://www.home-assistant.io/integrations/mcp%5Fserver/)) | No: the service must be reachable from the internet |

## Server map

| Layer | MCP server | Runs on | When |
| --- | --- | --- | --- |
| SolidCraft | Built in: `solidcraft-cli mcp` ([flaviocopes guide](https://flaviocopes.com/solidcraft/)) | Workstation | Any time |
| OpenSCAD | [quellant/openscad-mcp](https://github.com/quellant/openscad-mcp): render, export, analyse | Workstation | Step 3 |
| FreeCAD | [neka-nat/freecad-mcp](https://pypi.org/project/freecad-mcp/): FreeCAD addon plus a localhost RPC server | Workstation | Step 4 |
| OrcaSlicer | [orca-mcp](https://pypi.org/project/orca-mcp/): wraps the OrcaSlicer CLI to slice, sweep and analyse G-code | Workstation | Step 5 |
| Spoolman | [Disane87/spoolman-mcp](https://glama.ai/mcp/servers/Disane87/spoolman-mcp): the full Spoolman REST API | Workstation, talking to docker-host | Step 6, after phase 1 |
| Forgejo | [goern/forgejo-mcp](https://github.com/goern/forgejo-mcp): issues, pull requests, files, Actions | Workstation, talking to docker-host | Step 7, after phase 2 |
| Home Assistant | Built-in [Model Context Protocol Server](https://www.home-assistant.io/integrations/mcp%5Fserver/) | Home Assistant | Step 9, after phase 3 |
| Tinkercad, ElegooSlicer | None | n/a | Claude works on their exported files |

The printer itself gets no direct MCP server. A printer server would need another MQTT slot, so Claude reads printer state through Home Assistant. Revisit this on COSMOS, where Moonraker replaces the stock MQTT broker.

## Before you start

- Claude Code installed on your workstation, following Anthropic's documentation.
- The models repo cloned on your workstation (Part 2, step 3).
- OpenSCAD, FreeCAD, OrcaSlicer and SolidCraft installed.

## Step 1 · Install the runtimes

In PowerShell on your workstation:

```powershell
# uv runs the Python-based servers
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
# Node.js runs the Spoolman server
winget install OpenJS.NodeJS.LTS
```

Open a new terminal afterwards and check `uv --version` and `node --version`.

## Step 2 · Set environment variables

The repo's `.mcp.json` uses `${VAR}` placeholders, which Claude Code expands, so machine paths and tokens never go into Git ([Claude Code MCP docs](https://code.claude.com/docs/en/mcp?frame=0)). Set them once as Windows user variables. Check each path exists first:

```powershell
setx MODELS_REPO "C:\path\to\models"
setx OPENSCAD_PATH "C:\Program Files\OpenSCAD\openscad.exe"
setx ORCASLICER_PATH "C:\Program Files\OrcaSlicer\orca-slicer.exe"
setx SPOOLMAN_MCP_DIR "C:\tools\spoolman-mcp"
```

`FORGEJO_ACCESS_TOKEN` comes in step 7. Open a new terminal before starting Claude Code so it sees the variables.

## Step 3 · OpenSCAD

The server runs straight from its Git repo with `uv`, and finds OpenSCAD through `OPENSCAD_PATH` when it isn't on the PATH ([openscad-mcp README](https://github.com/quellant/openscad-mcp)). Nothing to install beyond step 1.

## Step 4 · FreeCAD

1. Clone the server: `git clone https://github.com/neka-nat/freecad-mcp.git C:\tools\freecad-mcp`.
2. In FreeCAD, open View → Panels → Python console and run `App.getUserAppDataDir()` to find your user data folder.
3. Copy `C:\tools\freecad-mcp\addon\FreeCADMCP` into the `Mod` folder inside it, then restart FreeCAD.
4. Switch to the MCP Addon workbench and click Start RPC Server. Tick Auto-Start Server so it starts with FreeCAD ([freecad-mcp](https://pypi.org/project/freecad-mcp/)).
5. Leave Remote Connections off, so the RPC server only listens on localhost.

## Step 5 · OrcaSlicer

1. Install the server: `uv tool install orca-mcp`.
2. Check `ORCASLICER_PATH` points at the OrcaSlicer executable. Some OrcaSlicer builds need a display even in CLI mode; on Windows that is already there ([orca-mcp](https://pypi.org/project/orca-mcp/)).
3. Use it for slicing only. Don't enable printer control, which would take an MQTT slot.

## Step 6 · Spoolman (after phase 1)

```powershell
git clone https://github.com/Disane87/spoolman-mcp.git C:\tools\spoolman-mcp
cd C:\tools\spoolman-mcp
npm install
npm run build
```

The server reads `SPOOLMAN_URL` and runs from `dist/index.js` ([spoolman-mcp](https://www.pkgstats.com/pkg:@disane-dev/spoolman-mcp)). If `npm run build` isn't defined, follow the README's current build step.

## Step 7 · Forgejo (after phase 2)

Forgejo tokens cover every repo their user can reach, so give Claude its own user:

1. In Forgejo, create a user `claude` and add it as a collaborator on `models` with write access only.
2. Signed in as `claude`: Settings → Applications → generate an access token with repository read and write.
3. Save it in your password manager, then `setx FORGEJO_ACCESS_TOKEN "<token>"`. It now lives in your Windows user environment; anyone using your Windows account can read it.
4. Download the forgejo-mcp release for Windows and set `setx FORGEJO_MCP_BIN "C:\tools\forgejo-mcp\forgejo-mcp.exe"`. It reads `FORGEJO_URL` and `FORGEJO_ACCESS_TOKEN` ([forgejo-mcp](https://mcpservers.org/servers/goern/forgejo-mcp)).

## Step 8 · Write the repo's .mcp.json

Create `.mcp.json` at the root of the models repo by hand. Don't use `claude mcp add --scope project` to edit it: a reported bug expands `${VAR}` placeholders into real values when it rewrites the file ([Claude Code issue #18692](https://github.com/anthropics/claude-code/issues/18692)).

```json
{
  "mcpServers": {
    "solidcraft": { "command": "solidcraft-cli", "args": ["mcp", "--allow-path", "${MODELS_REPO}"] },
    "openscad": {
      "command": "uv",
      "args": ["run", "--with", "git+https://github.com/quellant/openscad-mcp.git", "openscad-mcp"],
      "env": { "OPENSCAD_PATH": "${OPENSCAD_PATH}" }
    },
    "freecad": { "command": "uvx", "args": ["freecad-mcp"] },
    "orca": { "command": "orca-mcp", "env": { "ORCASLICER_PATH": "${ORCASLICER_PATH}" } },
    "spoolman": {
      "command": "node",
      "args": ["${SPOOLMAN_MCP_DIR}/dist/index.js"],
      "env": { "SPOOLMAN_URL": "http://docker-host.lan:7912" }
    },
    "forgejo": {
      "command": "${FORGEJO_MCP_BIN}",
      "args": ["--transport", "stdio"],
      "env": { "FORGEJO_URL": "http://docker-host.lan:3000", "FORGEJO_ACCESS_TOKEN": "${FORGEJO_ACCESS_TOKEN}" }
    }
  }
}
```

Leave out the Spoolman and Forgejo entries until those services exist. Commit the file: it holds no secrets. The first time you start Claude Code in the repo, it asks you to approve each project server.

## Step 9 · Home Assistant (after phase 3)

1. In Home Assistant: Settings → System → AI. If the Model Context Protocol card shows Enable, select it. The endpoint is `/api/mcp` ([Home Assistant MCP docs](https://www.home-assistant.io/integrations/mcp%5Fserver/)).
2. Expose only workshop entities (Part 5, step 7). Device control reaches only exposed entities.
3. Add it to Claude Code at user scope, so it isn't tied to the models repo:

```powershell
claude mcp add --scope user --transport http homeassistant http://<home-assistant-host>:8123/api/mcp
```

4. Start Claude Code, run `/mcp`, and sign in to Home Assistant. It uses OAuth; turn on Read-only in the integration's options if you only want Claude to look.

Don't add it as a custom connector in the Claude desktop app: those connect from Anthropic's cloud and need Home Assistant reachable from the internet. If the OAuth sign-in from Claude Code fails, the community [ha-mcp](https://github.com/homeassistant-ai/ha-mcp) server can run on your workstation bound to localhost instead.

## Step 10 · Test it

1. In the models repo, start Claude Code and run `claude mcp list` (or `/mcp` inside a session). Every server should show as connected.
2. Try one prompt per server, for example:
   - "Render `rack/1u-blank-panel` in OpenSCAD and export STL and 3MF to its export folder."
   - "Slice that 3MF with orca-mcp in PETG and tell me the grams and time."
   - "Which spools have less than 200 g left?"
   - "Open a Forgejo issue to add vent slots to the panel."
   - "Is the printer idle, and what's the bed temperature?"

## Guardrails

- **SolidCraft:** `--allow-path` limits file access to the models repo.
- **FreeCAD:** RPC server on localhost only.
- **Forgejo:** a separate `claude` user with access to `models` only.
- **Home Assistant:** only workshop entities exposed; read-only when you don't need control.
- **orca-mcp:** slicing only, no printer control.
- **Secrets:** tokens in your password manager and Windows user variables, never in `.mcp.json` or a doc.
- **Skills:** SolidCraft ships agent skills for modelling, editing and checking; add them if you use it often.

## How Claude helps at each step

1. **Design:** writes or edits OpenSCAD, drives SolidCraft or FreeCAD, and exports STEP and 3MF into `export/`.
2. **Library:** commits the model folder and `model.yaml`, and opens Forgejo issues for follow-ups.
3. **Slice:** compares settings with orca-mcp and estimates grams and time.
4. **Filament:** checks Spoolman has enough on each spool before a long print.
5. **Print and after:** reads progress and power from Home Assistant, then writes the Documentation entry.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Server shows failed in `/mcp` | Variable not set in this terminal | Open a new terminal after `setx`, then restart Claude Code |
| OpenSCAD server can't render | Wrong `OPENSCAD_PATH` | Point it at `openscad.exe` |
| FreeCAD tools time out | RPC server not running | Start it from the MCP Addon workbench |
| Real token appears in `.mcp.json` | Edited with `claude mcp add` | Restore the `${VAR}` placeholder and rotate the token |

## Done when

- [ ] uv and Node.js installed; environment variables set
- [ ] OpenSCAD, FreeCAD and orca-mcp servers connected
- [ ] `.mcp.json` committed with placeholders only
- [ ] Spoolman and Forgejo servers answer a read-only test
- [ ] Home Assistant connected from Claude Code with only workshop entities exposed
- [ ] Claude designs, exports and slices one test part end to end
