<p align="center"><img src="docs/banner.png" alt="Plinthwise print banner" width="100%"></p>

<h1 align="center">Plinthwise print</h1>

<p align="center"><b>The 3D printing add-on for Blender: print check, overhang and wall thickness analysis, auto orient, tree supports, resin hollowing and clean 3MF / STL export, all inside the 3D Viewport.</b></p>

<p align="center">
<img src="https://img.shields.io/badge/Blender-4.2%2B-f0a43a?style=for-the-badge" alt="Blender 4.2+">
<img src="https://img.shields.io/badge/Windows-x64-3a3a3d?style=for-the-badge" alt="Windows x64">
<img src="https://img.shields.io/badge/License-GPL--3.0-4cc27a?style=for-the-badge" alt="License">
<img src="https://img.shields.io/badge/Built%20by-Plinthwise-c4661c?style=for-the-badge" alt="Built by Plinthwise">
<img src="https://img.shields.io/badge/FDM%20%2B%20Resin-ready-5aa7e8?style=for-the-badge" alt="FDM and resin">
<img src="https://img.shields.io/badge/Export-3MF%20%7C%20STL%20%7C%20OBJ-6b5330?style=for-the-badge" alt="3MF STL OBJ export">
</p>

<p align="center"><a href="../../releases/latest"><img src="docs/badges/download.svg" alt="Download" height="56"></a></p>

<p align="center">
<a href="#install-and-create">Install</a> ·
<a href="#what-plinthwise-does">What it does</a> ·
<a href="#features">Features</a> ·
<a href="#screenshots">Screenshots</a> ·
<a href="#first-print-in-ten-minutes">Workflow</a> ·
<a href="#panel-reference">Panel reference</a> ·
<a href="#faq">FAQ</a> ·
<a href="#how-it-works-inside">How it works</a>
</p>

## Install and create

1. Download `plinthwise.zip` from [Releases](../../releases/latest).
2. In Blender, open **Edit → Preferences → Get Extensions → menu (˅) → Install from Disk**.
3. Select the ZIP (do not unpack it), enable **Plinthwise**, then open **3D Viewport → N → Plinth**.
4. In **Printer Profile**, pick your printer type (FDM or Resin) and build volume, or create a custom profile with your nozzle width and layer height.
5. Select a model and click **Run All Checks**: problems light up on the mesh, and each one has a fix button right next to it.

The release bundle targets Windows x64 with Blender 4.2 or later. Keep your scene in millimetres for the most readable numbers; scenes set up in metres are converted automatically.

---

## What Plinthwise does

Plinthwise turns Blender into a complete **3D print preparation** workspace. Most models that look perfect on screen are not ready for a printer: they have open edges, flipped normals, walls thinner than the nozzle, overhangs that will sag, or a pose that needs a forest of supports. Usually you discover that only after exporting to a slicer, going back to Blender, fixing, and exporting again.

Plinthwise moves that whole loop into the place where you model. It adds a **Plinth** tab to the 3D Viewport sidebar with a **print check** that reads your mesh the way a printer will, draws an **overhang map** and a **wall thickness map** directly on the surface, and gives you one-click fixes for each finding. When the mesh is healthy, it finds the best **print orientation**, grows easy-to-remove **tree supports**, **hollows resin prints** and places **drain holes**, then writes clean **3MF or STL files** with a time and material estimate you can trust.

It is a solid **3D print toolbox for Blender** for people who print what they model: miniature and figurine sculptors, product designers, cosplay prop makers, makers who print spare parts and brackets, jewellery designers working with resin, and teachers who run a printer in a classroom.

### Why it is useful

- **Fewer failed prints.** Overhangs, thin walls and non-manifold geometry are caught before you send anything to the printer.
- **No round trips.** Check, fix, orient, support and export without leaving Blender or switching between three programs.
- **Readable results.** Every check shows a clear status, a number and the exact faces involved, not a wall of warnings.
- **Material and time awareness.** Hollowing and orientation choices immediately show how much resin, filament and time they save.
- **Works with your existing scenes.** Modifiers are respected, units are handled for you, and nothing in your model changes until you press a fix button.

## Features

### Print check
A single **Run All Checks** button tests what matters for printing:
- **Manifold / watertight** test with open edge and hole count, plus **Make Manifold** repair.
- **Non-flat faces, zero-area faces and loose geometry** detection.
- **Self-intersections** between parts of the same object.
- **Fits build volume** against the active printer profile, with real dimensions in millimetres.
- **Volume and surface area** for quick material planning.
- **Select Issues** jumps to each problem in Edit Mode so you can fix it by hand if you prefer.

### Overhang analysis
The **overhang map** colors the mesh from neutral grey through amber to red as faces approach horizontal. Set the angle limit (45° is the classic FDM value, resin users often go to 30°), ignore the first layer, and see how many regions and how many square centimetres need support. The map updates live when you rotate the object, so finding a better pose becomes visual.

### Wall thickness check
A ray-sampled **wall thickness** analysis measures the real distance through the shell, not just the bounding box. Thin areas glow red, safe areas green and thick areas blue. A histogram shows the spread of thickness across the model, and **Thicken Selected** grows thin regions outward or inward by the amount you choose while keeping the outer surface if you need exact dimensions.

### Auto orient
**Auto Orient** tests up to 128 rotations of the selected object and ranks them by support area, print height and estimated time. The best four appear as thumbnails in a small dialog: apply one, preview another, or lock the Z rotation if the part has a fixed front. **Drop to Bed** and **Arrange on Bed** place several parts on the plate with an even gap.

### Tree supports
Generate **tree supports** that branch from a few trunks to many small tips, or switch to linear or grid styles. Control the angle threshold, tip and trunk diameter and density, keep supports touching only the bed, and avoid visible faces so marks stay hidden. Supports are real mesh objects in their own collection, so you can edit, delete or export them with the model.

### Hollow and drain for resin printing
**Hollow Object** turns a solid resin print into a shell of the thickness you set, with an optional inner lattice. A section view shows the cut so you can check the walls. **Drain holes** are placed at the lowest points automatically or by hand, and a trapped volume check makes sure no resin stays inside.

### Print report and export
The **Print Report** window lists every object with its size, volume, material use, time and status. Pick a layer height, infill and speed to refine the estimate, enter your filament or resin price to see the cost, and export to **3MF, STL or OBJ** with modifiers applied, supports included and print settings embedded in 3MF.

### Printer profiles
Ready profiles for common FDM build volumes (220, 256 and 300 mm class) and resin printers, plus custom profiles with nozzle width, layer height, build volume and material density.

## Screenshots

<p align="center"><img src="docs/01-overhang-check.png" alt="Print check and overhang map in the Plinth sidebar tab" width="100%"></p>
<p align="center"><i>Print Check with the overhang map: three regions under the belly of a spiral vase are past the 45° limit.</i></p>

<p align="center"><img src="docs/02-wall-thickness.png" alt="Wall thickness heatmap with histogram" width="100%"></p>
<p align="center"><i>Wall thickness analysis: a histogram, the thinnest spot at 0.62 mm and a one-click thicken fix.</i></p>

<p align="center"><img src="docs/03-auto-orient.png" alt="Auto orient dialog with ranked candidates" width="100%"></p>
<p align="center"><i>Auto Orient ranks candidate rotations by support area, height and print time.</i></p>

<p align="center"><img src="docs/04-tree-supports.png" alt="Tree supports under a ring stand" width="100%"></p>
<p align="center"><i>Tree supports with small contact tips that come off cleanly.</i></p>

<p align="center"><img src="docs/05-hollow-drain.png" alt="Hollowed resin model with drain holes and section view" width="100%"></p>
<p align="center"><i>Resin hollowing with a 2.0 mm shell, section view and automatic drain holes: 64% less resin.</i></p>

<p align="center"><img src="docs/06-print-report.png" alt="Print report window with time, material and export" width="100%"></p>
<p align="center"><i>Print Report: time, filament, resin and cost for the whole plate, then export to 3MF or STL.</i></p>

## First print in ten minutes

1. **Open your model** and make sure it is a single mesh object (join parts with Ctrl+J if needed).
2. **Choose a profile** in Printer Profile. For a typical FDM printer, keep `FDM 256 · 0.4 nozzle`.
3. **Run All Checks.** Fix red items first: click **Make Manifold** for open edges, then **Thicken Selected** for walls below the minimum.
4. **Look at the overhang map.** If many regions are amber or red, open **Auto Orient** and apply the top candidate.
5. **Add supports** only if overhangs remain. Tree style with "avoid visible faces" is a good default.
6. For resin, **Hollow Object** with a 2 mm shell and let Plinthwise place two drain holes.
7. Open the **Print Report**, check time and material, and **Export** to 3MF for your slicer.

## Panel reference

| Section | Setting | What it does |
|---|---|---|
| Printer Profile | Profile, Build volume, Process | Defines the printer the checks and estimates are based on |
| Print Check | Run All Checks, Select Issues | Runs every test and selects faulty geometry |
| Overhang | Max angle, Ignore bottom layer, Show in viewport | Controls the overhang map |
| Wall Thickness | Minimum wall, Nozzle width, Samples per face | Controls thickness sampling and the thin area threshold |
| Fix | Thicken by, Keep outer surface, Smooth after fix | Settings for the thicken operation |
| Orientation | Rank by, Candidates, Lock Z rotation, Drop to bed | Auto orient options |
| Placement | Arrange | Places several parts on the bed with a gap |
| Supports | Style, Angle threshold, Tip and trunk diameter, Density | Support generator options |
| Hollow | Shell thickness, Accuracy, Inner infill, Section view | Resin hollowing options |
| Drain Holes | Diameter, Count, Auto place | Drain hole placement and trapped volume check |
| Export (Report) | Format, Units, Apply modifiers, Include supports | Batch export of print files |

## FAQ

**Does Plinthwise replace my slicer?**
No. It prepares the model so that slicing is boring in the best way. You still slice in your usual slicer; Plinthwise makes sure the mesh, pose and supports are right before you get there.

**Will it change my model without asking?**
Never. Checks and maps are read-only overlays. Geometry changes only when you press a fix, hollow or support button, and every operation can be undone with Ctrl+Z.

**Does it work with modifiers?**
Yes. Checks run on the evaluated mesh, so mirror, solidify, boolean and subdivision results are taken into account. Export can apply them for you.

**Is it good for resin miniatures?**
Yes. Use a resin profile, set the overhang angle to around 30°, hollow larger figures and let auto drain holes do the rest.

**What about very dense sculpts?**
Thickness sampling scales with the face count. For multi-million-face sculpts, lower Samples per face or run the analysis on a decimated copy.

**Which units does it use?**
Millimetres everywhere in the interface. If your scene is in metres, values are converted on the fly.

## How it works inside

- **Mesh checks** run on the evaluated mesh using BMesh: edge manifold tests, face area and planarity checks, and a BVH tree for self-intersection queries.
- **Overhang map** compares each face normal to the build direction and writes the result to a color attribute shown by the Print Overlay, so it updates as you rotate.
- **Wall thickness** casts rays inward from sample points on each face against a BVH tree and stores the shortest hit distance per face.
- **Auto orient** samples rotations on a sphere, computes overhang area and height for each, and ranks them with a weighted score.
- **Tree supports** cluster overhang points, grow branches downward at the set angle and merge them into trunks, then build tapered tube meshes.
- **Hollowing** builds an inner offset surface with a voxel remesh at the chosen accuracy, then joins it with flipped normals; drain holes are boolean cylinders at the lowest shell points.
- **Estimates** combine volume, surface area, layer height, infill and speed into time and material figures.

## Compatibility and limits

- Blender 4.2 LTS or later on Windows x64.
- Works with mesh objects; curves and text are converted to mesh for checks.
- Estimates are planning numbers and can differ from your slicer by a few percent.
- Very large scenes are checked object by object to keep Blender responsive.

SEO keywords: blender 3d printing addon, 3d print toolbox for blender, blender print check, blender overhang analysis, blender wall thickness check, make mesh manifold blender, blender tree supports, hollow model for resin printing, blender export 3mf, blender stl export for 3d printing, auto orient for 3d printing, print ready models blender
