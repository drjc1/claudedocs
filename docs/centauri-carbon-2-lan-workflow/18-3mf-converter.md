# 3MF converter

A small self-hosted web app that turns a downloaded model (STL, OBJ, STEP, or a 3MF made for another printer) into a 3MF set up for the Centauri Carbon 2, using Elegoo's own printer and filament profiles. It's for downloads only: your own designs go through the models repo.

## What it does here

- Takes a file you downloaded, applies the CC2 printer profile and a filament preset, and writes a 3MF that ElegooSlicer opens ready to slice.
- Can send the result straight to Manyfold's Downloads library, kept apart from the inbox so Manyfold doesn't index it twice.

## Install

- Runs as a Docker container on docker-host, on one LAN port. Use a self-hosted 3MF converter you trust; this guide assumes it has a web UI and an optional Manyfold upload.
- Build its profile bundle from ElegooSlicer's system profiles on your workstation, following the converter's README, so its presets match your slicer.

## Baseline config

| Setting | Value | Why |
| --- | --- | --- |
| Reach | LAN only, behind your reverse proxy | Its API has no sign-in |
| Manyfold upload | An OAuth app in Manyfold with only the scopes the converter needs | It can upload, nothing more |
| Target library | Downloads | Keeps downloads out of the models repo and the inbox |
| Health check | The app's health endpoint | Your container manager restarts it if it hangs |

## First session

1. Download a model you want to print.
2. Open the converter, upload the file, and pick the CC2 and a filament preset.
3. Send the result to Manyfold's Downloads library, with the source URL and licence in the model's notes.
4. Open it in ElegooSlicer, slice and print.

## Daily use

Downloads go converter → Downloads library → slicer. Once you start editing one, adopt it into the models repo (Part 2, step 5b).

## Limits

- No sign-in on the API: never expose it outside the LAN.
- Output is only as good as the profile bundle; rebuild the bundle after an ElegooSlicer update.
