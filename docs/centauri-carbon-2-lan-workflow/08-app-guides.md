# App guides

One guide per app: how to install it, the baseline settings that fit this workflow, and a first session that gets you using it. The Parts tabs cover deploying the services; these guides cover setting each app up and learning it.

## The apps

| Guide | Runs on | Use it for |
| --- | --- | --- |
| OrcaSlicer | Workstation | Everyday slicing, calibration, Claude slicing via orca-mcp |
| ElegooSlicer | Workstation | Elegoo's CC2 and CANVAS profiles, four-colour jobs |
| OpenSCAD | Workstation | Parametric parts written as code, such as rack panels |
| FreeCAD | Workstation | Sketch-based parametric CAD with STEP export |
| SolidCraft | Workstation | Parametric CAD that Claude can drive directly |
| Tinkercad | Browser | Learning shapes quickly; quick one-offs |
| Spoolman | docker-host | Spool inventory and grams left |
| Spooler v2 | docker-host, phone | Printer dashboard, camera, filament tracking |
| Manyfold | docker-host | Browsing the model library |
| 3MF converter | docker-host | Turning downloaded models into CC2-ready 3MF files |
| GitLab (models repo) | GitLab.com; later self-hosted | Git hosting, issues, history |
| Home Assistant (printer) | Home Assistant | Workshop dashboard, power, alerts |

## How each guide is laid out

1. **What it does here:** its job in this workflow.
2. **Install:** where to get it and which version.
3. **Baseline config:** the settings to change on day one, and why.
4. **First session:** a guided task, 30 to 60 minutes, that ends with something real.
5. **Daily use:** the routine once it's set up.
6. **Go deeper:** the Learning track and official docs.

## Learning order

1. **Week 1:** OrcaSlicer, ElegooSlicer, Spoolman and Spooler v2. Print, calibrate, track filament.
2. **Week 2:** OpenSCAD or SolidCraft. Design your first rack part from the library template.
3. **Week 3:** FreeCAD, for sketch-based parts and STEP hand-offs.
4. **Alongside:** GitLab (models repo) and Manyfold as soon as phase 2 is built. Home Assistant once phase 3 lands.

Tinkercad is optional; it's fastest for learning to think in shapes.

## Where the deep learning lives

The Learning track teaches the craft:

- L3 · Slicer skills: every setting that matters, and the calibration order.
- L4 · CAD and design: design rules, the OpenSCAD and FreeCAD paths, measuring.
- The idea-to-print loop on the Learning track tab: how models move from idea to print.
- L7 · Learning resources and L8 · YouTube shortlist.

Filament preset names follow Spoolman (OrcaSlicer guide), and slicer profiles live in the models repo's `slicer-profiles/` folder.
