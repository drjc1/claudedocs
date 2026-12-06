# L4 · CAD and design for printing

Designing your own parts is the step from user to maker. Learn two tools well: OpenSCAD for parametric parts you describe in code, and FreeCAD for sketch-based parts you draw. The concepts carry across every CAD package, and the model library (Part 2) lets you switch tools per model. Installing each tool and a first session are in the App guides; this tab teaches design.

## CAD landscape

| Tool | Type | Cost and licence | Strengths | Weak spots | Verdict |
| --- | --- | --- | --- | --- | --- |
| [OpenSCAD](https://openscad.org/downloads) | Code, CSG | Free, GPL | Plain-text files diff in Git; parameters and Customizer; most rack generators use it | Outputs meshes, not STEP; fillets hard without BOSL2 | Core tool |
| [BOSL2](https://github.com/BelfrySCAD/BOSL2/wiki/Home) | OpenSCAD library | Free, open source | Rounded shapes, attachments, threads, screws, hinges, joiners | Big library to learn | Use from week 2 |
| [FreeCAD 1.1](https://freecad.github.io/Website/download/releases/1-1/) | Sketch-based parametric, BREP | Free, LGPL | Local, open, STEP export, Assembly built in; 1.1 added draggers, transparent previews, datum tools | Steeper learning curve | Core tool |
| SolidCraft | Sketch-based parametric, Rust | Free, MIT or Apache-2.0 | Fusion-like timeline; STEP and 3MF; built-in MCP server | Describes itself as early; fine for simple parts | For simple parts (App guide) |
| Tinkercad | Browser, blocks | Free | One-hour intro to 3D thinking | Not for precise parts; cloud only | Learning only (App guide) |
| [Onshape Free](https://cad.onshape.com/help/Content/plansfaqs.htm) | Browser, sketch-based | Free, but every document is public | Polished; huge tutorial base; runs anywhere | No private documents on Free | Use only to follow tutorials |
| [Fusion for personal use](https://www.autodesk.com/products/fusion-360/blog/the-10-document-limit-for-personal-use-explained-in-7-steps/) | Desktop and cloud, sketch-based | Free for hobby use, 10 editable documents | Industry standard; most YouTube tutorials | Closed, cloud-tied, limits change | Skip unless a tutorial needs it |
| [build123d](https://build123d.readthedocs.io/en/stable/) | Python CAD-as-code, BREP | Free, open source | Real fillets and STEP from code; OpenCascade kernel | Python setup; smaller community | Stretch goal |
| Blender | Mesh, sculpting | Free, GPL | Organic shapes, art, repairs | Not dimension-driven | Only for art |

## Concepts that transfer to every tool

1. **Sketch, constrain, feature.** Draw a 2D profile, lock it with dimensions and constraints, then pad, pocket or revolve it.
2. **Design intent.** Dimension what matters functionally, such as hole spacing, not what's easy to click.
3. **Parameters.** Put key sizes (wall thickness, clearance, U height) in variables or a spreadsheet.
4. **Fillets and chamfers last.** They break easily when earlier features change.
5. **File formats.** STEP keeps true geometry for CAD. 3MF keeps mesh plus units, colours and settings for slicers. STL is mesh only. Part 2 exports all three for every model.

## Design rules for FDM

| Rule | Starting value | Why |
| --- | --- | --- |
| Overhang limit | 45° from vertical without supports | Steeper droops |
| Bridges | Keep short, under about 20 mm, and test longer | Long spans sag |
| Minimum wall | 2 line widths, about 0.9 mm; 1.6 mm or more for strength | Single lines are fragile |
| Sliding clearance | 0.2–0.3 mm per side | Plastic swells at edges; use your tolerance test |
| Press fit | 0.05–0.1 mm per side | Measure, don't guess |
| Horizontal holes | Teardrop or flat-top shape | A round roof is an unsupported overhang |
| Vertical holes | Print about 0.1–0.2 mm small | Drill or ream, or oversize in CAD |
| Bottom edges | Chamfer, not fillet | A fillet on the bed is an overhang; a chamfer hides elephant's foot |
| Vertical edges | Fillet | Stronger and nicer to hold |
| Text | 0.6 mm or thicker strokes, 0.6–1 mm deep | Thinner disappears |
| Load direction | Along layers, not across | Layer bonds are the weakest axis |
| Large parts | Split with alignment pins, dovetails or bolt tabs | Bed is 256 mm |
| Counterbores over holes | Sacrificial layer or bridge trick | Lets you print screw pockets upside down |
| Nuts | Hex pocket 0.2–0.3 mm over across-flats | Captive nuts without glue |

## OpenSCAD path

1. **Install** the development snapshot with Manifold on (OpenSCAD App guide). The website still lists 2021.01 as stable; the snapshots are much faster.
2. **Edit in your own editor.** Open the `.scad` in Zed or VSCodium. In OpenSCAD tick Design › Automatic Reload and Preview so saves re-render.
3. **Learn the core language.** Primitives (`cube`, `cylinder`, `sphere`), transforms (`translate`, `rotate`, `mirror`), booleans (`union`, `difference`, `intersection`), `hull`, `linear_extrude`, modules, `for` loops and `$fn`.
4. **Expose parameters.** Comments on variables drive the Customizer panel, the same panel MakerWorld and Printables customisers use.
5. **Add BOSL2.** Unpack it as `BOSL2` into your OpenSCAD libraries folder (`Documents\OpenSCAD\libraries` on Windows). Start with `cuboid()` rounding, attachments, screws and joiners.
6. **Automate.** Render variants from the command line, for example `openscad -o blank-2u.3mf -D units=2 rack_blank.scad`. A Forgejo Actions runner could build every variant on commit later.

### Starter project: EIA-310 rack blank

A starting point for your own rack parts. It lives at `models/rack/1u-blank-panel/source/openscad/`. Check every number against a real panel and your rails before printing in ASA.

```openscad
// rack_blank.scad - EIA-310 blank panel, split for a 256 mm bed
units     = 1;      // rack units
rack      = 19;     // 19 or 10 (inch)
thickness = 4;      // panel thickness, mm
hole_d    = 6.6;    // M6 or 10-32 clearance
slot_len  = 10;     // slot length for side-to-side play
split     = true;   // print a 19-inch panel as two halves
$fn = 48;

U         = 44.45;                      // 1U in mm
height    = units * U - 0.79;           // standard panel clearance
width     = rack == 19 ? 482.6 : 254.0;
hole_span = rack == 19 ? 465.1 : 236.525; // hole centre to centre
hole_z    = [6.35, 38.1];               // top and bottom hole in each U

module slot(len, d)
    hull() for (s = [-1, 1]) translate([s * (len - d) / 2, 0]) circle(d = d);

module panel()
    linear_extrude(thickness) difference() {
        square([width, height]);
        for (u = [0 : units - 1], z = hole_z, s = [-1, 1])
            translate([width / 2 + s * hole_span / 2, u * U + z - 0.395])
                slot(slot_len, hole_d);
    }

if (split && rack == 19)
    // Left half. Mirror it for the right half, then join with an M4 strap.
    intersection() { panel(); cube([width / 2, height, thickness]); }
else
    panel();
```

Next steps for this file: add a lap joint at the split, a vent pattern, and a keystone cut-out module. Compare yours with the generators below.

### Rack generators worth studying

- [CageMaker PRCG](https://cults3d.com/:3061204): parametric OpenSCAD rack cages for devices; 5-inch, 10-inch and 19-inch.
- [Rack panel generator](https://makerworld.com/models/2961946): 6- to 25-inch blank and vented panels, with a split option joined by M4 screws.
- [Customisable 19-inch keystone panel](https://makerworld.com/en/models/2972381-customizable-19-keystone-panel): prints in two halves with a lock pin.
- [rackstack](https://github.com/jazwa/rackstack): a whole mini rack in OpenSCAD.
- [HomeRacker](https://makerworld.com/en/models/1503491): modular rack frames with a 19-inch adapter kit.

## FreeCAD path

1. **Install FreeCAD 1.1** (FreeCAD App guide). It runs natively on Windows, macOS and Linux.
2. **Part Design workflow:** create a Body, sketch on a plane, constrain until the sketch shows fully constrained, then Pad or Pocket.
3. **Drive it from a Spreadsheet.** Name cells (`wall`, `clearance`) and use them in constraints.
4. **Practise on real objects:** a Raspberry Pi 5 case, a switch bracket, a cable comb.
5. **Assemblies:** use the built-in Assembly workbench to check fits before printing.
6. **Export** STEP for keeping and 3MF for the slicer, into the model's `export/` folder.

## Measuring real hardware

1. Measure each dimension three times with calipers and record the largest.
2. Photograph the device beside a ruler for hole positions.
3. Add clearance from your tolerance test.
4. Print a **fit slice**: a 2–3 mm thick cut through the critical section. It takes minutes, not hours.
5. Only then print the full part.

## Done when

- [ ] OpenSCAD snapshot installed with Manifold; BOSL2 working
- [ ] Ten small OpenSCAD exercises done (box, lid, hook, knob, cable clip...)
- [ ] Rack blank printed and fitted in a real rack
- [ ] One device tray or cage designed for a real device and fitted first time
- [ ] FreeCAD: a fully constrained, spreadsheet-driven part
- [ ] FreeCAD: a three-part assembly that prints and fits without filing
- [ ] All CAD source committed to the models repo

## Sources

- [OpenSCAD downloads](https://openscad.org/downloads) and [snapshot discussion](https://lists.openscad.org/empathy/thread/FAP73KWTGJQ37CU4MWJ4YDF35FCLWP2E)
- [BOSL2 wiki](https://github.com/BelfrySCAD/BOSL2/wiki/Home)
- [FreeCAD 1.1 release notes](https://freecad.github.io/Website/download/releases/1-1/)
- [Onshape plans FAQ](https://cad.onshape.com/help/Content/plansfaqs.htm) (Free plan documents are public)
- [SolidCraft README](https://raw.githubusercontent.com/bherbruck/solidcraft/main/README.md) and [Fabbaloo on SolidCraft](https://www.fabbaloo.com/?p=241350)
- [build123d docs](https://build123d.readthedocs.io/en/stable/)
