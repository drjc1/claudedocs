# GitLab (models repo)

GitLab hosts the models repo, `<you>/print`: history, diffs, large files (LFS) and issues. It starts on GitLab.com's free tier, which gives 10 GiB for the repo and LFS together, and moves to a self-hosted GitLab later, with the cloud project kept as a push mirror for backup. Deployment is in Part 2.

## Baseline config

1. **Two-factor:** turn it on for your account and for `claude-bot`.
2. **SSH key:** your public key in User settings → SSH Keys (Part 2, step 2). docker-host pulls with a read-only deploy key on the project instead.
3. **Members:** the project stays private; you as Owner, `claude-bot` as Developer on this project only.
4. **LFS:** on by default on GitLab.com; check it under Settings → General → Visibility.
5. **Labels:** `idea`, `to-print`, `printed`, `fix` and `redesign`, so issues work as a print queue.
6. **Backups:** GitLab.com is the backup until you self-host. After that, push mirroring to the GitLab.com project keeps it current; mirror over HTTPS so LFS objects go too.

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
4. Open the commit in GitLab and compare the `.scad` diff.

## Daily use

1. `git pull` before you start; commit source and exports together; push when done.
2. One commit per change, with what changed and why.
3. Use issues as the print queue: `to-print` → `printed`.
4. Let Claude open issues, read diffs or commit through the GitLab MCP server (Part 6).

## Go deeper

- Part 2 for deployment, the deploy key and the stack repo.
- [GitLab docs](https://docs.gitlab.com/) for LFS, push mirroring and, later, a self-managed install.
