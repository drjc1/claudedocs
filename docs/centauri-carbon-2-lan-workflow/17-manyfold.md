# Manyfold

Manyfold is the library's front window: browse models in interactive 3D and organise them by tags, creators and collections ([Railway listing](https://railway.com/deploy/manyfold.md)). It reads the read-only copy of the models repo; Git remains the source of truth. Deployment is in Part 2.

## Baseline config

1. **Admin account:** created on first visit (Part 2, step 5). Save it in your password manager.
2. **Library:** one library at `/libraries/models`.
3. **Keep it private:** Manyfold can share models on the Fediverse ([Railway listing](https://railway.com/deploy/manyfold.md)). Leave every sharing and federation option off; this library stays on the LAN.
4. **Uploads:** the library is mounted read-only, so add models through Git, not Manyfold's upload button.
5. **Tags:** create a tag per top-level folder (rack, workshop, household) plus material tags (PLA, PETG, ASA).

## First session (about 20 minutes)

1. Push a new model from your workstation and wait for the 15-minute pull, or run a scan.
2. Find it in Manyfold and spin it in the 3D viewer.
3. Tag it, and add it to a collection such as "Rack build".
4. Add an external model you've downloaded (with its licence noted in `README.md`) and set its creator.

## Daily use

1. Browse here to find a part; open its folder on your workstation to edit or slice it.
2. Tag new models when they appear.
3. If a model looks wrong, check `git lfs pull` ran on docker-host (Part 2 troubleshooting).

## Go deeper

- Part 2 for deployment, the folder layout and the pull timer.
- [Manyfold on GitHub](https://github.com/manyfold3d/manyfold).
