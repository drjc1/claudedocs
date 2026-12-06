# Tinkercad

Tinkercad is Autodesk's free browser CAD: you drag solids and holes together. It's the fastest way to learn to think in shapes, but its designs live in Autodesk's cloud and leave only as meshes. Use it for learning and quick one-offs; rebuild anything worth keeping in a parametric tool.

## Set up

1. Sign in at tinkercad.com with a free Autodesk account. No install is needed.
2. It exports STL, OBJ and SVG, and imports STL, OBJ and SVG files under 25 MB ([Wikipedia](https://en.Wikipedia.com/wiki/Tinkercad), [UT Health guide](https://libguides.uthscsa.edu/3Dmodeling/saving-files)).
3. It has no MCP server and no local files, so Claude works on its exports.

## Baseline habits

1. Set the workplane grid to 1 mm (Snap Grid, bottom right) so sizes are exact.
2. Name each design the same as its model folder in the library.
3. Copy each design's link into `source/tinkercad/design-link.txt`.

## First session: a name tag (about 30 minutes)

1. Create a new 3D design.
2. Drag in a Box and size it 60 × 20 × 3 mm with the corner handles.
3. Drag in Text, type your name, and set it 2 mm tall. Lift it 3 mm so it sits on the box.
4. Add a Cylinder hole, 4 mm across, at one end. Select all and Group.
5. Export → STL. Save it to `household/name-tag/export/` and the design link to `source/tinkercad/`.
6. Slice it in OrcaSlicer and print it. For two colours, export the text and the tag separately and assign them to CANVAS slots in ElegooSlicer.

## When to move on

Once you want a dimension to drive the rest of a part, move to OpenSCAD, SolidCraft or FreeCAD. Tinkercad can't give you parameters.

## Go deeper

- L4 · CAD and design compares the CAD tools.
- Tinkercad's own Learn lessons, inside the app.
