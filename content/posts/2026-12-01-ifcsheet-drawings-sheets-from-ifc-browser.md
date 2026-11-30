---
title: "IfcSheet produces drawings and sheets from IFC models in the browser"
date: "2026-12-01 00:00:00"
lastmod: "2026-12-01 00:00:00"
slug: "ifcsheet-drawings-sheets-from-ifc-browser"
draft: true
author: "Moult"
description: "IfcSheet is an MPL-2.0 browser application from BIMvoice that opens an IFC model and produces plans, sections, elevations and sheets with dimensions and tags, exporting to PDF, SVG and DXF."
tags: ["IfcSheet", "IFClite", "Architecture"]
cover:
  image: "/uploads/2026/12/ifcsheet-floor-plan-sheet.webp"
  alt: "Sheet A-101 from the IfcSheet demo project: two floor plans of a block of flats at 1:100 with room names and areas, door and window tags, dimensions and section marks, and a title block in the lower right corner"
  hiddenInSingle: false
  hiddenInList: false
---
[IfcSheet](https://github.com/BIMvoice/ifc-sheet) is a free software application that produces drawings and documentation from existing IFC models in the browser. It is developed by BIMvoice (Ionut Ciuntuc and Petru Conduraru) and published under the Mozilla Public License 2.0. The repository has been on GitHub since October 2026, and the project was [announced on the OSArch forum](https://community.osarch.org/discussion/3853/ifcsheet-what-came-out-of-the-live-drawing-discussion) on 26 November 2026 as the outcome of an earlier discussion about whether drawings in Bonsai should be live views instead of generated files. A [hosted version](https://ifcsheet.bimvoice.com) is available to try.

A user opens an IFC model, for example from Bonsai, FreeCAD, Revit or ArchiCAD, and creates floor plans, sections and elevations that are displayed as they are worked on, without a separate generate step. The views can be annotated with CAD-style drafting commands, text and leaders, dimensions, level marks, grid axes, hatches and element tags. Tags follow elements by GlobalId, so renaming an element updates the tags that point to it. Views are placed as viewports on A0 to A4 sheets with a title block, door and window schedules are read from the model, and sheets and views are exported to PDF, SVG and DXF. Projects are saved as a `.bvproj` package with named versions.

IfcSheet is not a modelling tool: it does not create, move or delete elements, and only element properties can be edited and exported back to IFC. IFC parsing and geometry run locally in WebAssembly, so the model is not uploaded. The application is built on [ifc-lite](https://github.com/LTplus-AG/ifc-lite) by LTplus-AG, which provides the parser, geometry engine, renderer and 2D section cutting, with BIMvoice adding the drafting, annotation, sheet, schedule and DXF layers. The README describes the project as early and in active development, and not yet a replacement for a full CAD package.
