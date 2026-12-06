# Part 2 · Model library and Git

Phase 2 keeps every model in one Git repo on Forgejo, with Manyfold showing a read-only copy as a 3D gallery. It needs no printer, so build it while waiting for delivery. Allow 2 to 3 hours.

## How the pieces fit

1. You edit models on your workstation and push to Forgejo on docker-host.
2. Forgejo stores repos as bare Git data, with no files to browse, so docker-host keeps a separate working copy at `/srv/models`.
3. A timer pulls that copy every 15 minutes, large files included.
4. Manyfold reads the copy read-only and shows it as a gallery.

## Before you start

- docker-host running Docker with the Compose plugin (`docker compose version` works).
- `docker-host.lan` resolving (Part 1, step 5).
- Git on your workstation (Git for Windows includes Git LFS).
- Your SSH key available through your password manager's SSH agent, or `ssh-agent`.
- Two password-manager items ready: "Forgejo admin" and "Manyfold secret".

Stacks live in `/opt/stacks/<name>/` on docker-host, one folder per service. Keep away from ports 80 and 443 if another app on the host (a reverse proxy or app store such as Runtipi) already uses them.

## Step 1 · Deploy Forgejo

Forgejo publishes container images at `codeberg.org/forgejo/forgejo`, and its compose example maps ports 3000 and 22 ([Forgejo Docker docs](https://forgejo.org/docs/latest/admin/installation-docker)). With no database configured it uses SQLite ([Forgejo docs](https://forgejo.org/docs/v15.0/admin/installation/docker/)). Git LFS stays off until `LFS_START_SERVER` is true ([Gitea LFS docs, which Forgejo inherits](https://git.fb1.uni-bremen.de/davrot/forgejo_backup/src/commit/4da20765e8b0a8f9be1e16ee6b8f4fe96bee10ed/docs/content/administration/git-lfs-support.en-us.md)).

1. Create the folder:

```bash
sudo mkdir -p /opt/stacks/forgejo && sudo chown $USER: /opt/stacks/forgejo
cd /opt/stacks/forgejo
```

2. Create `compose.yaml`:

```yaml
services:
  forgejo:
    image: codeberg.org/forgejo/forgejo:17     # major version; minor updates come automatically
    container_name: forgejo
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - FORGEJO__server__ROOT_URL=http://docker-host.lan:3000/
      - FORGEJO__server__SSH_DOMAIN=docker-host.lan
      - FORGEJO__server__SSH_PORT=222
      - FORGEJO__server__LFS_START_SERVER=true
    volumes:
      - ./forgejo:/data
      - /etc/localtime:/etc/localtime:ro
    ports:
      - 3000:3000
      - 222:22
    restart: unless-stopped
```

3. Start it: `docker compose up -d`, then `docker compose logs -f` until it settles.
4. Open `http://docker-host.lan:3000`. On the setup page, keep SQLite3, check the domain, SSH port 222 and base URL, and create the administrator account. Save the password in your password manager.

Upgrading between major versions (17 to 18) needs a manual check, so change the tag by hand after reading the release notes.

## Step 2 · Add your SSH key and create the repo

1. In Forgejo: avatar → Settings → SSH / GPG Keys → Add key. Paste your public key.
2. Test from your workstation:

Add a host entry to `~/.ssh/config` on your workstation, so the SSH port and user don't need typing:

```text
Host forgejo
  HostName docker-host.lan
  Port 222
  User git
```

Then test it:

```powershell
ssh -T forgejo
```

3. Click + → New repository. Name it `models`, make it private, and leave it empty.

## Step 3 · Lay out the library on your workstation

```powershell
git lfs install
git clone forgejo:<you>/models.git
cd models
```

Create the structure below, the `.gitattributes` and `.gitignore` files, and a `_template` folder holding a blank `model.yaml` and `README.md`. Then commit and push:

```powershell
git add .
git commit -m "Library layout"
git push
```

## Tool-agnostic layout

Each model keeps its source in whatever app made it, next to neutral exports any app can open. Switching apps means opening the export in the new tool and saving its source beside the old one.

```text
models/
  rack/
    1u-blank-panel/
      model.yaml           metadata: tools used, units, parameters, status
      README.md            what it is, print notes
      source/
        openscad/          1u-blank-panel.scad, params.json
        freecad/           1u-blank-panel.FCStd
        solidcraft/        1u-blank-panel.sc
        tinkercad/         design-link.txt plus the exported .obj
      export/
        1u-blank-panel.step   solid hand-off between CAD apps
        1u-blank-panel.3mf    mesh for slicers and Manyfold
        1u-blank-panel.stl
      print/
        orcaslicer/        OrcaSlicer project .3mf
        elegooslicer/      ElegooSlicer project .3mf
      images/              preview.png
  workshop/
  household/
  slicer-profiles/
    orcaslicer/            exported preset bundles
    elegooslicer/
  _template/
  .gitattributes
  .gitignore
  .mcp.json                Claude MCP servers for this repo (Part 6)
```

**Rules**

1. One model, one folder. A model may have source in several tools at once.
2. Every model has at least one file in `export/`. STEP is the hand-off between parametric tools; 3MF and STL go to slicers and Manyfold.
3. `model.yaml` records which tool is the current source of truth, so you and Claude know which file to edit.
4. A new tool needs no restructure: add `source/<tool>/` and keep exporting to `export/`.
5. Sliced G-code stays out of Git. It is rebuilt from the slicer project.

**model.yaml template**

```yaml
name: 1U blank panel
primary_source: openscad        # the file to edit
sources: [openscad, freecad]
units: mm
parameters: {height_u: 1, depth_mm: 3, vent_slots: true}
material: PETG
status: draft                   # idea | draft | printed | retired
notes: Print face-down, no supports
```

**.gitattributes**

```text
*.stl   filter=lfs diff=lfs merge=lfs -text
*.3mf   filter=lfs diff=lfs merge=lfs -text
*.obj   filter=lfs diff=lfs merge=lfs -text
*.step  filter=lfs diff=lfs merge=lfs -text
*.FCStd filter=lfs diff=lfs merge=lfs -text
*.sc    filter=lfs diff=lfs merge=lfs -text
*.png   filter=lfs diff=lfs merge=lfs -text
```

**.gitignore**

```text
*.gcode
*.FCBak
.env
```

`.scad`, `model.yaml` and README files stay as normal Git text, so their changes show as diffs.

## What each app reads and writes

| App | Native source | Exports | Imports | Hand-off route |
| --- | --- | --- | --- | --- |
| OpenSCAD | `.scad` text, diffable in Git | STL, 3MF | STL, SVG, DXF | Mesh only, no STEP. FreeCAD can import `.scad` with OpenSCAD installed ([FreeCAD formats](https://wiki.freecad.org/Import_Export/cs)). |
| FreeCAD | `.FCStd` (binary) | STEP, STL, SCAD | STEP, STL, SCAD | STEP both ways ([FreeCAD formats](https://gitea.suzanne.soy/suzanne.soy/FreeCAD-Doc/raw/branch/master/localwiki/Import_Export-de.html)). |
| SolidCraft | `.sc` | STEP, IGES, 3MF, STL, OBJ, glTF | Same set | STEP both ways ([SolidCraft package notes](https://winget.ragerworks.com/package/bherbruck.SolidCraft)). |
| Tinkercad | Cloud only | STL, OBJ, SVG | STL, OBJ, SVG under 25 MB | Mesh out only. Keep the design link and export ([Wikipedia](https://en.Wikipedia.com/wiki/Tinkercad)). |

Tinkercad suits learning: its designs live in Autodesk's cloud and can't come back as editable solids. Rebuild anything worth keeping in a parametric tool.

## Step 4 · Create docker-host's working copy

Use a read-only deploy key, so docker-host can pull but never push.

1. On docker-host, install Git LFS and make a key:

```bash
sudo apt install git git-lfs
ssh-keygen -t ed25519 -f ~/.ssh/models_deploy -N "" -C "docker-host models pull"
cat ~/.ssh/models_deploy.pub
```

2. In Forgejo: `models` repo → Settings → Deploy keys → Add. Paste the key and leave write access off.
3. Add to `~/.ssh/config` on docker-host:

```text
Host forgejo-models
  HostName docker-host.lan
  Port 222
  User git
  IdentityFile ~/.ssh/models_deploy
```

4. Clone and pull the large files:

```bash
sudo mkdir -p /srv/models && sudo chown $USER: /srv/models
git lfs install
git clone forgejo-models:<you>/models.git /srv/models
cd /srv/models && git lfs pull
```

## Step 5 · Deploy Manyfold and Valkey

Manyfold needs a separate Redis or Valkey instance. SQLite works, though the linuxserver docs recommend Postgres or MariaDB for performance. If `SECRET_KEY_BASE` is unset, a random key is generated on first start and the database is locked to it ([linuxserver docs](https://docs.linuxserver.io/images/docker-manyfold)).

1. Create `/opt/stacks/manyfold/` and generate the secret:

```bash
docker run --rm -it --entrypoint /bin/bash lscr.io/linuxserver/manyfold:latest generate-secret
```

2. Put it in `/opt/stacks/manyfold/.env` as `MANYFOLD_SECRET=...` and in your password manager.
3. Create `compose.yaml`. Set `PUID` and `PGID` to the output of `id -u` and `id -g`, so Manyfold can read `/srv/models`. Set `TZ` to your own time zone name:

```yaml
services:
  manyfold:
    image: lscr.io/linuxserver/manyfold:latest   # pin a version once tested
    container_name: manyfold
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=<your/timezone>
      - DATABASE_URL=sqlite3:/config/manyfold.sqlite3
      - REDIS_URL=redis://manyfold-valkey:6379/0
      - SECRET_KEY_BASE=${MANYFOLD_SECRET}
    volumes:
      - ./config:/config
      - /srv/models:/libraries/models:ro
    ports:
      - 3214:3214
    depends_on:
      - manyfold-valkey
    restart: unless-stopped

  manyfold-valkey:
    image: valkey/valkey:8-alpine                 # pin a version once tested
    container_name: manyfold-valkey
    volumes:
      - ./valkey:/data
    restart: unless-stopped
```

4. `docker compose up -d`, then open `http://docker-host.lan:3214` and create the admin account.
5. Add a library with the path `/libraries/models` and run a scan.

The library is mounted read-only so Manyfold can't change the Git tree. The linuxserver docs don't say whether a read-only library works, so test the first scan. If it fails, remove `:ro` and let `git status` show any changes Manyfold makes. Manyfold is built for print files such as STL, OBJ and 3MF ([Project Awesome](https://project-awesome.org/r/manyfold3d-manyfold)); check how it groups a folder holding source files and exports together.

## Step 6 · Pull new models automatically

1. Create `/etc/systemd/system/models-pull.service` (replace `<you>`):

```ini
[Unit]
Description=Pull the models repo for Manyfold
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
User=<you>
WorkingDirectory=/srv/models
ExecStart=/usr/bin/git pull --ff-only
ExecStart=/usr/bin/git lfs pull
```

2. Create `/etc/systemd/system/models-pull.timer`:

```ini
[Unit]
Description=Pull the models repo every 15 minutes

[Timer]
OnBootSec=2min
OnUnitActiveSec=15min

[Install]
WantedBy=timers.target
```

3. Enable it and check:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now models-pull.timer
systemctl list-timers models-pull.timer
journalctl -u models-pull.service -n 20
```

If new models don't show in Manyfold after a pull, run a scan from the library page.

## Step 7 · Put the stack config in Git

1. On docker-host: `cd /opt/stacks && git init`.
2. Add a `.gitignore` with `**/.env`, `**/config/`, `**/forgejo/`, `**/valkey/` and `**/data/`, so secrets and data never get committed.
3. Add an `.env.example` per stack listing the variable names only.
4. Create a private `homelab-stacks` repo in Forgejo and push.

A move to new hardware (such as a Proxmox cluster) then becomes: clone the repo, copy each `.env` from your password manager, restore the data folders, `docker compose up -d`.

If you'd rather not run Docker on Proxmox, the community-scripts project has a [Manyfold LXC script](https://community-scripts.org/scripts/manyfold). Keep the same `SECRET_KEY_BASE` either way, because the database is locked to it.

## Adding a model, day to day

1. Copy `_template` to `<category>/<model-slug>/`.
2. Design in any app and save its source under `source/<tool>/`.
3. Export STEP (if the tool can) and 3MF to `export/`.
4. Slice, and save the slicer project under `print/<slicer>/`.
5. Update `model.yaml`, commit, push. Manyfold shows it within 15 minutes.

To switch tools on an existing model, open its STEP (or 3MF, for mesh-only tools) in the new app, save the new source under `source/<new-tool>/`, and change `primary_source`.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Manyfold shows tiny files or broken previews | LFS pointers, not files | Run `git lfs pull` in `/srv/models` and check the timer |
| Push of an STL is rejected | LFS server off | Check `FORGEJO__server__LFS_START_SERVER=true`, then recreate the container |
| Manyfold can't read the library | PUID/PGID don't match the folder owner | Match them to `id -u` and `id -g` |
| `ssh -T` hangs | Wrong port | Forgejo SSH is on 222, not 22 |

## Done when

- [ ] Forgejo running with LFS on, admin password in your password manager
- [ ] `models` repo pushed with the layout, `.gitattributes`, `.gitignore` and `_template`
- [ ] Working copy at `/srv/models` with large files pulled
- [ ] Manyfold and Valkey running, library scanned
- [ ] Timer pulling every 15 minutes
- [ ] A test model pushed from your workstation appears in Manyfold
- [ ] `/opt/stacks` pushed to `homelab-stacks`, no secrets in it
