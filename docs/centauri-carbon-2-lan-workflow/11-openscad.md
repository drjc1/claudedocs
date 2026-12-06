# OpenSCAD

OpenSCAD builds models from code: you write shapes and parameters, and it renders the solid. It suits rack panels, brackets and anything you'll resize later, and its plain-text `.scad` files diff cleanly in Git. Claude can write and render it through openscad-mcp.

## Install

1. Go to the OpenSCAD downloads page and take a **development snapshot**, not the 2021.01 release. 2021.01 is still the last formal release, and the snapshots carry years of improvements ([OpenSCAD mailing list](https://lists.openscad.org/empathy/thread/FAP73KWTGJQ37CU4MWJ4YDF35FCLWP2E)).
2. Snapshots install alongside a release build, so you can keep both ([OpenSCAD downloads](https://openscad.org/downloads)).
3. Note the install path for `OPENSCAD_PATH` in Part 6.

## Baseline config

1. **Geometry backend:** Preferences → Advanced → 3D Rendering → Backend → Manifold. It is much faster than CGAL ([OpenSCAD mailing list](https://lists.openscad.org/empathy/thread/D6KV3ZLXHLBHSITSQ5GPUZUKHURU4ABE)), and recent snapshots already default to it.
2. **External editor (optional):** edit `.scad` files in Zed or VSCodium and let OpenSCAD reload on save: hide the built-in editor and turn on automatic reload and preview.
3. **Libraries:** File → Show Library Folder opens your user library folder. Add BOSL2 there for fillets, threads and rounded boxes.
4. **Customizer:** keep tunable values as top-level variables with range comments, so Window → Customizer shows them as sliders. Save named parameter sets to `params.json` next to the model.

## First session: a parametric cable clip (about 45 minutes)

1. Copy `_template` to `workshop/cable-clip/` in the models repo.
2. Create `source/openscad/cable-clip.scad`:

```openscad
// Cable clip: change the values, or use the Customizer
width  = 20;   // [10:1:40]
height = 12;   // [8:1:30]
thick  = 8;    // [4:1:15]
cable_d = 6;   // [3:0.5:12]
slot   = 4;    // [2:0.5:10] opening width

$fn = 64;
difference() {
  cube([width, height, thick]);
  translate([width/2, height/2, -1]) cylinder(d = cable_d, h = thick + 2);
  translate([width/2 - slot/2, height/2, -1]) cube([slot, height, thick + 2]);
}
```

3. Press F5 to preview, then F6 to render.
4. Open Window → Customizer and change `cable_d`. Watch it update.
5. File → Export → 3MF, and again as STL, into `export/`.
6. Fill in `model.yaml` (`primary_source: openscad`), commit and push.
7. Print it in PETG and check the clip grips your cable. Adjust `slot`, re-export, reprint.

Next, try the starter rack blank in L4 · CAD and design.

## Daily use

1. Start from a library module rather than raw cubes once you know BOSL2.
2. Keep every dimension a named variable at the top of the file.
3. Export STL and 3MF after every change, then commit source and exports together.
4. Ask Claude to draft or modify a `.scad` file and render it through openscad-mcp.

## Go deeper

- L4 · CAD and design: the OpenSCAD path, the starter rack project and design rules.
- The OpenSCAD manual and cheat sheet, linked from openscad.org.
