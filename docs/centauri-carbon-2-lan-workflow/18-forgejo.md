# Forgejo

Forgejo hosts the models repo and `homelab-stacks` on docker-host: history, diffs, large files and issues. If you already know Git from GitHub or GitLab, this guide covers what's specific to this setup. Deployment is in Part 2.

## Baseline config

1. **Close sign-ups:** add `FORGEJO__service__DISABLE_REGISTRATION=true` to the compose file's environment and recreate the container. Only you and the `claude` user need accounts.
2. **Two-factor:** turn on TOTP for your admin account in Settings → Security.
3. **SSH key:** your public key, added in Settings → SSH / GPG Keys (Part 2, step 2).
4. **LFS:** on through `LFS_START_SERVER` (Part 2, step 1).
5. **Labels on `models`:** `idea`, `to-print`, `printed`, `fix` and `redesign`, so issues work as a print queue.
6. **Backups:** include `/opt/stacks/forgejo/forgejo` in docker-host's backups.

## First session (about 20 minutes)

1. Open an issue on `models`: "Print cable clip in PETG", label `to-print`.
2. On your workstation, edit the clip's `.scad`, re-export, then:

```powershell
git pull
git add workshop/cable-clip
git commit -m "Cable clip: widen slot to 4.5 mm (closes #1)"
git push
git lfs ls-files
```

3. Check the issue closed itself, and that `git lfs ls-files` lists the STL and 3MF.
4. Open the commit in Forgejo and compare the `.scad` diff.

## Daily use

1. `git pull` before you start; commit source and exports together; push when done.
2. One commit per change, with what changed and why.
3. Use issues as the print queue: `to-print` → `printed`.
4. Let Claude open issues, read diffs or commit through forgejo-mcp (Part 6).

## Go deeper

- Part 2 for deployment, the deploy key and the stack repo.
- [Forgejo Docker docs](https://forgejo.org/docs/latest/admin/installation-docker) for upgrades.
