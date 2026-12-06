# FreeCAD

FreeCAD is sketch-based parametric CAD: draw a constrained 2D sketch, then pad, pocket and fillet it into a solid. It reads and writes STEP, so it's the hand-off point for parts from other tools and suppliers. Claude can drive it through freecad-mcp.

## Install

1. Download the installer from freecad.org. This guide targets the 1.1 series ([FreeCAD 1.1 release notes](https://wiki.freecad.org/Release_notes_1.1/bg)); its point releases are fixes only, so take the newest 1.1.x.
2. 1.1 keeps its settings in a versioned folder ([Re-News](https://medium.com/@Re-News/freecad-1-1-arrives-with-major-ux-core-and-engineering-workflow-enhancements-bd5f3bfec0e1)). That's why Part 6 finds the addon folder with `App.getUserAppDataDir()` rather than a fixed path.
3. Files saved in 1.1 may not open in older versions, so keep every machine on 1.1.

## Baseline config (Edit → Preferences)

1. **Units:** General → Units → Standard (mm, kg, s), with 2 decimals.
2. **Start-up workbench:** General → set it to Part Design, where most printable parts are made.
3. **Navigation:** Display → Navigation → pick a style whose mouse buttons you like. Learn one and keep it.
4. **Auto-save and backups:** General → Document → keep backup files on. `.FCBak` files are ignored by the repo's `.gitignore`.
5. **MCP addon:** install it as in Part 6, step 4.

## First session: a mounting bracket (about 60 minutes)

1. Copy `_template` to `workshop/mount-bracket/`.
2. Switch to Part Design and click Create body.
3. Create sketch on the XY plane. Draw a rectangle, then add dimension constraints: 60 × 20 mm. Constrain it until the sketch turns fully constrained.
4. Close the sketch and Pad it 4 mm.
5. Select the top face, create a new sketch, and draw two circles. Constrain them to 4.5 mm diameter, 10 mm from each end.
6. Close it and Pocket "Through all" to make the screw holes.
7. Select the outer vertical edges and Fillet them at 2 mm.
8. Save as `source/freecad/mount-bracket.FCStd`.
9. Select the body: File → Export → STEP to `export/`, and again as STL.
10. Change the 60 mm constraint to 80 mm and watch the whole part update. That's parametric design.
11. Fill in `model.yaml` (`primary_source: freecad`), commit and push.

## Daily use

1. Keep key dimensions in a Spreadsheet and reference them from sketch constraints.
2. Fully constrain every sketch before padding it.
3. Export STEP and STL after each change; commit `.FCStd` and exports together.
4. Ask Claude, through freecad-mcp, to inspect a model or add features while you watch.

## Go deeper

- L4 · CAD and design: the FreeCAD path and measuring parts.
- The [FreeCAD 1.1 release notes](https://wiki.freecad.org/Release_notes_1.1/bg) for what's new.
