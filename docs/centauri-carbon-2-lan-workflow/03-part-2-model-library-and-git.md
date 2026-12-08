# Part 2 · Model library and Git

Phase 2 keeps every model in one private Git repo on GitLab.com (`<you>/print` in this guide), with Manyfold showing a read-only copy as a 3D gallery. GitLab.com is the home for now; later the repo can move to a self-hosted GitLab on the LAN, with GitLab.com as its backup mirror (step 8). Phase 2 needs no printer, so build it while waiting for delivery. Allow about 2 hours.

## How the pieces fit

1. You edit models on your workstation and push to `<you>/print` on GitLab.com.
2. GitLab stores repos as bare Git data, with no files to browse, so docker-host keeps a separate working copy at `/srv/models`.
3. A timer pulls that copy every 15 minutes, large files included, using a read-only deploy key.
4. Manyfold reads the copy read-only and shows it as a gallery: the **Designs** library.
5. Downloaded models stay out of Git. A self-hosted 3MF converter on docker-host turns them into ElegooSlicer projects for the CC2 under `/srv/3d/models`, then uploads the ones you approve through Manyfold's API into a second, writable **Downloads** library at `/srv/3d/library` (step 5b).
6. Later, the Git loop can point at a self-hosted GitLab instead, and that instance push-mirrors every change back to GitLab.com.

## Before you start

- docker-host running Docker with the Compose plugin (`docker compose version` works).
- `docker-host.lan` resolving (Part 1, step 5), and docker-host able to reach gitlab.com on port 22.
- Git on your workstation (Git for Windows includes Git LFS).
- Your SSH key on your GitLab.com account, served by your password manager's SSH agent or `ssh-agent`.
- A password-manager item ready: "Manyfold secret".

Stacks live in `/opt/stacks/<name>/` on docker-host, one folder per service. Keep away from ports 80 and 443 if another app on the host (a reverse proxy or app store such as Runtipi) already uses them.

## Step 1 · Create the project on GitLab.com

Nothing to deploy: GitLab.com hosts the repo, with Git LFS built in. A Free project gets 10 GiB for its repository and LFS together; past that it turns read-only and pushes are refused ([GitLab storage docs](https://docs.gitlab.com/user/storage_usage_quotas)). Check Settings → Usage quotas now and then.

1. Select **New project → Create blank project**. Name `print`, your namespace, visibility **Private**. Untick "Initialize repository with a README", so your first push sets the layout.
2. **Settings → General → Visibility, project features, permissions:** check that Git Large File Storage is on.
3. **Manage → Members:** if Claude works on the repo, invite a separate account for it (`claude-bot` in this guide) as **Developer** on this project only.
4. **Settings → Repository → Protected branches:** keep `main` protected, set Allowed to push and merge to Developers + Maintainers so Claude can commit, and leave force push off.

A project in your personal namespace can't use group features such as group deploy tokens. Everything this guide uses works at project level.

## Step 2 · Check your SSH key

1. In GitLab: avatar → **Edit profile → SSH Keys**. If your key isn't there yet, paste its public key and add it.
2. Test from your workstation. Expect "Welcome to GitLab, @\<you>!":

```powershell
ssh -T git@gitlab.com
```

## Step 3 · Lay out the library on your workstation

```powershell
git lfs install
git clone git@gitlab.com:<you>/print.git models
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

2. In GitLab: `<you>/print` → **Settings → Repository → Deploy keys → Add new key**. Title it "docker-host models pull", paste the key, and leave "Grant write permissions to this key" off ([GitLab deploy keys](https://docs.gitlab.com/user/project/deploy_keys)).
3. Add to `~/.ssh/config` on docker-host:

```text
Host gitlab-print
  HostName gitlab.com
  User git
  IdentityFile ~/.ssh/models_deploy
  IdentitiesOnly yes
```

4. Clone and pull the large files:

```bash
sudo mkdir -p /srv/models && sudo chown $USER: /srv/models
git lfs install
git clone gitlab-print:<you>/print.git /srv/models
cd /srv/models && git lfs pull
```

Git LFS moves large files over HTTPS even when the remote is SSH; it gets its credentials through the SSH key. If `git lfs pull` fails here, see Troubleshooting for the deploy-token fallback.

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
      - /srv/models:/libraries/models:ro           # Designs: the Git working copy
      - /srv/3d/library:/libraries/downloads        # Downloads: converter uploads land here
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
5. Add two libraries and scan both: **Designs** at `/libraries/models` and **Downloads** at `/libraries/downloads`.

The library is mounted read-only so Manyfold can't change the Git tree. The linuxserver docs don't say whether a read-only library works, so test the first scan. If it fails, remove `:ro` and let `git status` show any changes Manyfold makes. Manyfold is built for print files such as STL, OBJ and 3MF ([Project Awesome](https://project-awesome.org/r/manyfold3d-manyfold)); check how it groups a folder holding source files and exports together.

## Step 5b · Connect a 3MF converter

A self-hosted 3MF converter makes downloaded models printable on the CC2. It takes a `.3mf` from Bambu Studio, OrcaSlicer, Creality Print, PrusaSlicer or Cura, or an `.stl`, `.obj` or model archive, and writes an ElegooSlicer project for the CC2 0.4 mm nozzle with the four CANVAS slots mapped. This guide assumes one that runs in Docker on docker-host with a web UI, converts in place beside the source, and uploads approved results to Manyfold through Manyfold's API (an OAuth application). Here it does one job: downloads in, CC2 projects out. Your own designs keep their Git route.

| Folder | On docker-host | In Manyfold |
| --- | --- | --- |
| Inbox: downloads and conversions | `/srv/3d/models` | Not a library |
| Downloads library | `/srv/3d/library` | `/libraries/downloads`, writable |
| Designs library (Git copy) | `/srv/models` | `/libraries/models`, read-only |

Keep the inbox and the Downloads library apart. If Manyfold scanned the inbox, every source file, converted copy and upload would show up two or three times.

1. On docker-host: `sudo mkdir -p /srv/3d/models /srv/3d/library && sudo chown $USER: /srv/3d/models /srv/3d/library`, before Manyfold starts. Mount `/srv/3d/models` into the converter.
2. In Manyfold, as admin: **Settings → Applications** (or `/oauth/applications`) → **New Application**. Redirect URI `urn:ietf:wg:oauth:2.0:oob`, and tick every scope your converter requests. Check its code as well as its README: a token missing a scope the code asks for fails.
3. In Manyfold's settings, make **Downloads** the library that new uploads go to, in case the converter doesn't pick one.
4. In the converter's settings, enter Manyfold's URL (`http://docker-host.lan:3214`) and the application's client ID and secret, and test the connection. Save the secret in your password manager, and keep the converter's data folder out of any config backup that goes to Git.
5. Leave any optional AI server blank unless you run one.

Open its CC2 results in ElegooSlicer first; check slot mapping if you open them in OrcaSlicer. The converter can't see `/srv/models`, so it never touches the Git copy.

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
2. Add a `.gitignore` with `**/.env`, `**/config/`, `**/valkey/` and `**/data/`, so secrets and data never get committed.
3. Add an `.env.example` per stack listing the variable names only.
4. Push it to a private repo of your own on GitLab, or add it as a folder in an existing host-config repo.

A move to new hardware (such as a Proxmox cluster) then becomes: clone the repo, copy each `.env` from your password manager, restore the data folders, `docker compose up -d`.

If you'd rather not run Docker on Proxmox, the community-scripts project has a [Manyfold LXC script](https://community-scripts.org/scripts/manyfold). Keep the same `SECRET_KEY_BASE` either way, because the database is locked to it.

## Step 8 · Later: self-hosted GitLab, GitLab.com as backup

Optional. Do it once you have a host to spare. The loop stays the same; only where the primary repo lives changes.

|  | Now | Later |
| --- | --- | --- |
| Primary repo | `<you>/print` on GitLab.com | `<you>/print` on a self-hosted GitLab CE, e.g. `gitlab.lan` |
| Backup | Your clones on your workstation and docker-host | GitLab.com `<you>/print`, fed by a push mirror |
| docker-host and Manyfold pull from | GitLab.com | The self-hosted instance, over the LAN |
| Claude writes through | A GitLab connector or Claude Code | Claude Code on your workstation |

**Size the host.** GitLab's single-node baseline is 8 vCPU and 16 GB of memory, and a memory-constrained single node can run in 8 GB ([GitLab requirements](https://docs.gitlab.com/install/requirements)). Use GitLab CE, which needs less than EE, in its own VM. Keep it off a host where another app already holds ports 80 and 443; GitLab wants 22, 80 and 443.

**Move the repo.**

1. Install GitLab CE, create your user and an empty private project `<you>/print`, and add your SSH key.
2. Copy Git history and every LFS object across from your workstation:

```powershell
git clone --mirror git@gitlab.com:<you>/print.git print-mirror
cd print-mirror
git lfs fetch --all
git push --mirror git@gitlab.lan:<you>/print.git
git lfs push --all git@gitlab.lan:<you>/print.git
```

3. Issues and labels don't travel with Git. For a handful, re-create them. For many, try GitLab's project export and import, which needs the self-hosted version close to GitLab.com's.

**Turn GitLab.com into the backup.**

1. On the self-hosted project: **Settings → Repository → Mirroring repositories**. URL `https://gitlab.com/<you>/print.git`, direction **Push**, password a GitLab.com personal access token with `write_repository` only and an expiry date. Save the token in your password manager.
2. Use the HTTPS URL, not SSH: push mirrors carry LFS objects only over HTTPS ([GitLab mirroring troubleshooting](https://docs.gitlab.com/user/project/repository/mirror/troubleshooting)). Push mirroring is in GitLab Free ([push mirroring](https://docs.gitlab.com/user/project/repository/mirror/push/)).
3. Select **Update now** and check the GitLab.com project shows the latest commit and its STL and 3MF files.
4. From now on, never push to GitLab.com directly. A diverged branch stops the mirror with an error. Drop `claude-bot` to Reporter on the GitLab.com project so Claude can read the backup but not write to it.

**Repoint the loop.**

1. Your workstation: `git remote set-url origin git@gitlab.lan:<you>/print.git`.
2. docker-host: add the same deploy key to the self-hosted project, then change `HostName` under `Host gitlab-print` in `~/.ssh/config` to `gitlab.lan`. The timer and Manyfold need no change.
3. Claude Code: point the GitLab MCP server at the self-hosted instance (Part 6, step 7).
4. Back up the self-hosted instance itself with `gitlab-backup`. The mirror holds Git data only, not issues or settings.

The mirror updates on every push to the self-hosted instance, so GitLab.com stays at most one push behind.

## Adding a model, day to day

1. Copy `_template` to `<category>/<model-slug>/`.
2. Design in any app and save its source under `source/<tool>/`.
3. Export STEP (if the tool can) and 3MF to `export/`.
4. Slice, and save the slicer project under `print/<slicer>/`.
5. Update `model.yaml`, commit, push. Manyfold shows it within 15 minutes.

To switch tools on an existing model, open its STEP (or 3MF, for mesh-only tools) in the new app, save the new source under `source/<new-tool>/`, and change `primary_source`.

**A downloaded model, day to day**

1. Download the model with its licence, and note the source URL.
2. Upload the file or archive in the converter's web UI, or put it under `/srv/3d/models` and convert it from there. Dry-run a big folder first if the converter offers it.
3. Read the conversion report: source printer, CC2 preset and plate, the filament per CANVAS slot, and any warnings.
4. Send the good results to Manyfold, then check the title, tags, licence and source URL on the way in.
5. Open the CC2 project in ElegooSlicer, check the slot colours against the spools loaded, slice and print.
6. If you start changing the model itself, adopt it: copy it into the Git layout (`<category>/<model-slug>/`), put the source URL and licence in `model.yaml`, and carry on as one of your designs.
7. Now and then, clear finished jobs in the converter and prune the inbox: Manyfold keeps its own copy.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Manyfold shows tiny files or broken previews | LFS pointers, not files | Run `git lfs pull` in `/srv/models` and check the timer |
| `git lfs pull` on docker-host fails with an auth error | LFS over the deploy key refused | Create a project deploy token (Settings → Repository → Deploy tokens, `read_repository` only), save it in your password manager, and switch the working copy to an HTTPS remote that uses it |
| Push rejected: project is read-only | Repository plus LFS passed 10 GiB | Check Settings → Usage quotas; prune old exports or buy storage |
| Manyfold can't read the library | PUID/PGID don't match the folder owner | Match them to `id -u` and `id -g` |
| `ssh -T git@gitlab.com` asks for a password | Key not loaded or not on the account | Unlock your password manager so its SSH agent serves the key; check the key is on your account |
| Claude can't push to `main` | `main` protected for Maintainers only | Allow Developers to push in Protected branches (step 1) |
| Converter can't reach Manyfold | Manyfold not deployed yet, or wrong URL or client | Finish step 5, then recheck step 5b |
| Converter's Manyfold test fails with a scope or 401 error | The OAuth application lacks a scope the converter requests | Edit the application and add the missing scopes (step 5b) |

## Done when

- [ ] `<you>/print` created on GitLab.com, private, LFS on, `claude-bot` a Developer if Claude works on it
- [ ] `<you>/print` pushed with the layout, `.gitattributes`, `.gitignore` and `_template`
- [ ] Working copy at `/srv/models` with large files pulled through the read-only deploy key
- [ ] Manyfold and Valkey running, both libraries scanned
- [ ] Timer pulling every 15 minutes
- [ ] A test model pushed from your workstation appears in Manyfold
- [ ] `/opt/stacks` in a private Git repo, no secrets in it
- [ ] Converter connected to Manyfold, secret in your password manager
- [ ] One downloaded 3MF converted, sent to Manyfold and opened in ElegooSlicer
