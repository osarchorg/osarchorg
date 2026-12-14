---
title: "TrueDraft CAD: an AGPL browser tool for 2D/3D floor plans with DXF, PDF and STL export"
date: "2026-12-15 00:00:00"
lastmod: "2026-12-15 00:00:00"
slug: "truedraft-cad-agpl-browser-floor-plans"
draft: true
author: "Moult"
description: "TrueDraft CAD is an AGPL-3.0 floor plan drafting tool that runs in the browser, with multi-storey plans, a 3D view, DXF import and export, scaled PDF sheets and STL export. The source can be self-hosted; the hosted version charges for unwatermarked exports."
tags: ["TrueDraft CAD", "Architecture"]
cover:
  image: "/uploads/2026/12/truedraft-cad-split-2d-plan-3d-cutaway.webp"
  alt: "TrueDraft CAD in a browser showing a dimensioned ground floor plan of a two-storey house on the left, a 3D cutaway view of the same house on the right, and a panel with title block, scale and sheet size settings"
  hiddenInSingle: false
  hiddenInList: false
---
[TrueDraft CAD](https://github.com/truedraftcad/truedraft-cad) is a floor plan drafting tool that runs in the browser, published under the AGPL-3.0 licence. It is written in TypeScript with SvelteKit and uses Three.js for its 3D view. The repository has been on GitHub since 26 November 2026, and the developers [introduced the project on the OSArch forum](https://community.osarch.org/discussion/3910/truedraft-cad-agpl-3-0-browser-2d-3d-floor-plan-cad-dxf-r12-ac1009) on 10 December 2026. Version 1.5.0, released on 13 December 2026, added dragging rooms as a unit, editing dimensions on the canvas, wall constraints and reusable wall types, based on a contribution from a community member.

Plans are drawn as chains of walls with snapping and typed dimensions, in imperial or metric units, with doors, windows, stairs and a symbol library. According to the README, a building can have up to six storeys and a basement, with the floor below shown as a reference, and enclosed rooms are detected automatically to calculate areas and material quantities. The 3D view shows the storeys stacked, as a cutaway or as a walkthrough. An existing drawing can be brought in by importing an ASCII DXF file or by tracing over a calibrated image or PDF underlay. Output formats are vector PDF sheets at architectural scales, DXF R12 with AIA layer names, SVG, CSV quantities, and OBJ and STL meshes, the latter intended for 3D printing scale models. The tool is aimed at schematic layouts and does not read or write IFC; in the forum post the developers say they are evaluating a minimal IFC export of walls and openings.

The project is commercially funded. In the forum thread the developers state that the whole codebase, including the exporters, is in the public repository and can be self-hosted. On the [hosted version](https://www.truedraftcad.com/studio), drafting, DXF import and saving project files work without an account, PDF output is watermarked, and unwatermarked exports are sold as one-time licences. An optional feature that traces walls from a photo or sketch relies on an external AI vision service configured on the server.
