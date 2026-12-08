# Learning track

This track takes you from unboxing to expert. Expert here means three things: you design your own parametric parts, you print them reliably in engineering materials, and you can diagnose a failure from the part in your hand. Budget about 12 months at a few evenings a week.

Parts 1 to 6 build the stack, and the App guides set up each tool. This track teaches the skill.

## The lessons

| Tab | Covers |
| --- | --- |
| L1 · Foundations | FDM basics, vocabulary, CC2 specs, bench, tool kit, first run, first five prints |
| L2 · Materials | Material table, drying, CANVAS spool notes, buying filament |
| L3 · Slicer skills | Orca vs ElegooSlicer, presets, every settings group, calibration order, profiles in Git |
| L4 · CAD and design | CAD tools, FDM design rules, OpenSCAD rack blank, FreeCAD path, measuring hardware |
| L5 · Troubleshooting | Symptom table, CC2 error codes, maintenance schedule, spares |
| L6 · Expert track | Skill ladder, expert techniques, capstone projects, firmware notes |
| L7 · Learning resources | Read-and-watch cross-reference, channel directory, communities |
| L8 · YouTube shortlist | Twelve channels to trial, with a verdict column |

## Learning stages

These run alongside the build phases on the main tab. S0 and S1 overlap build phases 0 and 1; the rest follow at your own pace. Each stage has a task tag (#s0 to #s7) in the Task checklist and points at the lesson tabs it uses.

1. **S0 · Bench and safety** (1 evening). Site, ventilation, tool kit, dry box.
   - Done when: the printer has a level, vented home and both slicers open the CC2 profile.
2. **S1 · Unbox and first prints** (1 weekend). Firmware first, full calibration, first single and four-colour prints.
   - Done when: five clean PLA prints, one of them four-colour, logged in Documentation.
3. **S2 · Slicer literacy** (2 to 3 weeks). Every Orca settings group, the full calibration suite per filament.
   - Done when: tuned PLA and PETG profiles are exported and committed to `slicer-profiles/`.
4. **S3 · Materials** (1 to 2 months). PETG, ASA, TPU, drying and storage.
   - Done when: one test bracket printed in four materials, with results logged.
5. **S4 · Code CAD** (1 to 2 months). OpenSCAD and BOSL2 from first cube to a parametric rack blank.
   - Done when: a rack blank and a device tray of your own design fit first time.
6. **S5 · GUI CAD** (1 to 2 months). Sketch, constrain, pad, pocket, fillet, assemblies in FreeCAD.
   - Done when: a three-part assembly with clearances prints and fits without filing.
7. **S6 · Workflow habit** (2 to 4 weekends). Use the library, Spoolman and the Git layout on every job.
   - Done when: every part on the shelf traces back to a source file, a profile and a log entry.
8. **S7 · Expert track** (ongoing, 3 to 6 months). Engineering materials, heat-set inserts, failure analysis, publishing.
   - Done when: the L6 · Expert track checklist is ticked.

## Learning decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Daily slicer | OrcaSlicer, with ElegooSlicer beside it | ElegooSlicer is an Orca fork with Elegoo profiles, device control and CANVAS support, so it covers anything stock Orca can't |
| Multicolour jobs | ElegooSlicer until stock Orca is proven with CANVAS | Elegoo adds the CANVAS glue in its fork. Test Orca slot mapping and LAN send in phase 1, then decide |
| Code CAD | OpenSCAD snapshot (Manifold on) plus BOSL2 | Text files diff in Git; parameters drive variants; most rack generators are already OpenSCAD |
| GUI CAD | FreeCAD 1.1 first; Onshape Free only for following tutorials | Both free. FreeCAD is open source and local. Onshape Free makes every document public |
| Quick and simple CAD | SolidCraft for simple parts, Tinkercad for learning | Both have App guides. SolidCraft has a built-in MCP server |
| Watch list | build123d | Python CAD-as-code with real fillets and STEP, for later |
| Material ladder | PLA, then PETG, ASA, TPU, then carbon-fibre blends | Each step adds one new variable. ASA suits rack gear that sits in heat |

## The idea-to-print loop

Work runs in this order. An imperfect print goes back to the design or the profile; it is never just reprinted and hoped over.

1. **Need.** Write it as one line in your task inbox.
2. **Search** Printables and MakerWorld first. Five minutes of searching saves a weekend of CAD.
3. **Design or remix** in whichever CAD tool suits the part. Commit the source to the models repo.
4. **Store downloads** outside Git: run them through a 3MF converter and send them to Manyfold's Downloads library, with the source URL and licence in the model's notes. Adopt one into the models repo, with its source and licence in `model.yaml`, only when you start editing it (Part 2, step 5b).
5. **Slice** with a tuned profile. Save the project 3MF in the model's `print/` folder.
6. **Print.** Spooler v2 deducts the filament in Spoolman.
7. **Inspect** with calipers and a fit test.
8. **Log** a Documentation entry and a Changelog row.
9. **Refine** the design or the profile, then tag a release.

### Where models come from

| Site | Run by | Good for | Watch for |
| --- | --- | --- | --- |
| [Printables](https://www.printables.com) | Prusa | Functional parts, homelab and rack gear, good search | Licences vary per model |
| [MakerWorld](https://makerworld.com) | Bambu Lab | Huge catalogue, Customizer (OpenSCAD) models | Print profiles target Bambu printers; re-slice for the CC2 |
| Thingiverse | UltiMaker | Old classics, OpenSCAD Customizer originals | Ageing site, mixed quality |
| Thangs | Thangs | Search across sites, geometric search | Account walls |
| GrabCAD | Stratasys | Manufacturer STEP files for real hardware | CAD, not print-ready |
| Nexprint | Elegoo | Built into ElegooSlicer | Smaller catalogue |
| [3dprint.social](https://connect.fediforum.org/open-social-web-platforms-for-self-hosting/manyfold/) | Manyfold flagship | Federated, independent creators | Small but growing |

Read each model's licence before you remix or sell. CC BY-NC means no commercial use. Tag models in Manyfold by use (`rack`, `workshop`, `home`), material (`asa`, `tpu`) and status (`printed`, `to-print`).

## Sources

- [Elegoo CC2 Combo product page](https://us.elegoo.com/pages/elegoo-centauri-carbon-2-combo) (build volume, CANVAS)
- [Printago: ElegooSlicer is an OrcaSlicer fork](https://printago.io/blog/elegoo-slicer)
- [Onshape plans FAQ](https://cad.onshape.com/help/Content/plansfaqs.htm)
- [Fabbaloo: Manyfold federation](https://www.fabbaloo.com/?p=234653)
