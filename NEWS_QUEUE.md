# News publishing queue

Last reviewed: 23 December 2026. These posts are drafts, not scheduled publications.
The order below follows their draft dates and does not set a publishing priority.
Review each post and set its publication date when approving it for publication.

| Draft | Source |
| --- | --- |
| Blender 5.3 released with native 3D Gaussian splat support | [Read draft](content/posts/2026-11-23-blender-5-3-released.md) |
| CreaBIM publishes a GPL-licensed BIM modeller written in Rust with IFC exchange | [Read draft](content/posts/2026-11-23-creabim-rust-bim-modeller.md) |
| That Open Engine 3.5 and 3.6 add WebGPU rendering, point clouds and Gaussian splats | [Read draft](content/posts/2026-11-23-that-open-engine-3-5-3-6-webgpu-reality-capture.md) |
| F3D 4.0 viewer adds support for FreeCAD files | [Read draft](content/posts/2026-11-23-f3d-4-0-freecad-file-support.md) |
| Wanderer CAD brings CAD-style precision drafting tools to Blender | [Read draft](content/posts/2026-11-23-wanderer-cad-blender-precision-drafting.md) |
| redcolumn: an open-source PDF markup and takeoff tool for construction drawings | [Read draft](content/posts/2026-11-30-redcolumn-open-source-pdf-markup-takeoff.md) |
| IfcSheet produces drawings and sheets from IFC models in the browser | [Read draft](content/posts/2026-12-01-ifcsheet-drawings-sheets-from-ifc-browser.md) |
| Open Frame Studio: open-source window frame design with IFC export from the OpenAEC Foundation | [Read draft](content/posts/2026-12-01-open-frame-studio-window-frame-design-ifc.md) |
| FreeCAD 26.3 released, the first version on a calendar-based schedule | [Read draft](content/posts/2026-12-07-freecad-26-3-released.md) |
| Rodeo: an AGPL browser CAD and BIM editor that reads IFC, Revit, Archicad and DWG files | [Read draft](content/posts/2026-12-07-rodeo-agpl-browser-cad-bim-editor.md) |
| That Open Platform opens to the public with usage-based pricing | [Read draft](content/posts/2026-12-11-that-open-platform-public-launch-usage-pricing.md) |
| Open BIM Suite: an LGPL 3D viewer from the OpenAEC Foundation that opens IFC, Revit, Archicad, SketchUp and point clouds | [Read draft](content/posts/2026-12-11-open-bim-suite-lgpl-3d-viewer-openaec.md) |
| Bonsai BIM: The Living Book, a free CC BY-SA guide to Bonsai | [Read draft](content/posts/2026-12-11-bonsai-bim-living-book-free-guide.md) |
| ifc2ca updated in IfcOpenShell: structural IFC models run end to end in Code_Aster | [Read draft](content/posts/2026-12-11-ifc2ca-ifcopenshell-code-aster-update.md) |
| ifcnext: an LGPL IFC toolkit in Rust that memory-maps models instead of loading them | [Read draft](content/posts/2026-12-15-ifcnext-lgpl-rust-ifc-toolkit.md) |
| bSDD-Toolkit becomes a browser app for editing buildingSMART Data Dictionary content | [Read draft](content/posts/2026-12-15-bsdd-toolkit-web-app.md) |
| TrueDraft CAD: an AGPL browser tool for 2D/3D floor plans with DXF, PDF and STL export | [Read draft](content/posts/2026-12-15-truedraft-cad-agpl-browser-floor-plans.md) |
| Bonsai gains interactive editing of road and rail alignments on a development branch | [Read draft](content/posts/2026-12-19-bonsai-interactive-road-rail-alignment-editing.md) |
| OSArch Community forum moves to Threadbare, an AGPL forum written for it | [Read draft](content/posts/2026-12-19-osarch-forum-moves-to-threadbare.md) |
| ConstructCraft: a GPL-licensed BIM authoring application in Rust with IFC import and export | [Read draft](content/posts/2026-12-19-constructcraft-gpl-rust-bim-authoring.md) |
| Lapin: an MIT-licensed BIM modeller built natively on the IFC schema | [Read draft](content/posts/2026-12-19-lapin-mit-bim-modeller-native-ifc.md) |
| Hestia: open-source BIM for residential design that runs in the browser | [Read draft](content/posts/2026-12-19-hestia-open-source-residential-bim-browser.md) |
| bim-skills: an MIT-licensed collection of AI agent skills for IFC, IDS, BCF and BIM coordination | [Read draft](content/posts/2026-12-19-bim-skills-ai-agent-skills-ifc-ids-bcf.md) |
| SAM Scheduler: a GPL-licensed construction scheduler that opens, edits and saves XER files | [Read draft](content/posts/2026-12-23-sam-scheduler-gpl-construction-scheduler-xer.md) |
| Steerline adds vehicle swept-path analysis to Open CAD Studio | [Read draft](content/posts/2026-12-23-steerline-swept-path-analysis-open-cad-studio.md) |
| Manhattan in IFC: an openly licensed 1.7 GB IFC4X3 city model for testing viewers and tools | [Read draft](content/posts/2026-12-23-manhattan-ifc-open-city-model.md) |

## Next newsletter

**8 of 10 new posts published.** Drafts do not count.

The last issue included [FreeCAD now runs in the browser through WebAssembly](content/posts/2026-11-26-freecad-webassembly-browser-port.md)
(26 November 2026). The shared cutoff and ten-post target live in
[data/newsletter.toml](data/newsletter.toml).

Check the current count before preparing an issue:

```sh
python scripts/generate_newsletter.py --status
```

The command is authoritative if this snapshot is out of date. After publishing a
post, remove its row and update the count and review date here. After sending a
newsletter, update the cutoff to its newest included post, then refresh this
list's count. Generating newsletter files does not send an issue or move the
cutoff. See the [newsletter workflow](README.md#newsletter-schedule).

To preview drafts locally:

```sh
hugo server --buildDrafts
```
