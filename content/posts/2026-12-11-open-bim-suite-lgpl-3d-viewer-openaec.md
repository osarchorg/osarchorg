---
title: "Open BIM Suite: an LGPL 3D viewer from the OpenAEC Foundation that opens IFC, Revit, Archicad, SketchUp and point clouds"
date: "2026-12-11 00:00:00"
lastmod: "2026-12-11 00:00:00"
slug: "open-bim-suite-lgpl-3d-viewer-openaec"
draft: true
author: "Moult"
description: "Open BIM Suite, first released as Open 3D Viewer Studio, is a 3D viewer from the OpenAEC Foundation for the desktop and the browser. It opens IFC and many native BIM, CAD, GIS and point cloud formats and saves models as IFC."
tags: ["Open BIM Suite", "OpenAEC", "IFClite", "Architecture", "Construction"]
cover:
  image: "/uploads/2026/12/open-3d-viewer-studio-sketchup-house-model.webp"
  alt: "The Open 3D Viewer Studio window in its light theme showing a SketchUp model of a house with a red roof on a green plot, with the list of models and layers on the left and file properties such as format, size and triangle count on the right"
  hiddenInSingle: false
  hiddenInList: false
---
[Open BIM Suite](https://github.com/OpenAEC-Foundation/open-bim-suite) is a 3D viewer for building models from the OpenAEC Foundation. It was first published as Open 3D Viewer Studio and has been released under the suite name since version 2026.46.1; a separate [releases repository](https://github.com/OpenAEC-Foundation/open-3d-viewer-studio) keeps the earlier name. Version 2026.49.1 was released on 30 November 2026 with installers for Windows, macOS and Linux, and the same Rust code base runs as a [browser version](https://open-3d-viewer.open-aec.com) on WebGPU, where files are read locally and not uploaded. The viewer's own source is licensed LGPL-3.0-or-later.

According to the README, the viewer opens IFC, IFC5 (IFCX, alpha), Revit, SketchUp, Archicad, Tekla Structures, Allplan, DWG, DXF, MicroStation DGN, STEP, CityJSON, CityGML, glTF, USD and Rhino files, among others, as well as LAS, LAZ, E57 and other point clouds and Gaussian splat scenes. Support for several native formats, including Archicad, Tekla Structures and Allplan, is marked beta. Models can be measured, sectioned and exploded per storey or element, several models can be loaded together, and any opened model can be saved as IFC 4 or IFC 4x3 with storeys, classes, properties and materials, with geometry written as triangulated face sets. IFC files are read with IFClite, and DWG and DXF through acadrust. An MCP server lets AI agents operate the desktop app, and the same application also holds a BIM modeller in beta and an outline of a BIM validator.

The README lists limits that matter for free software users. Revit files open in the desktop app only, through the foundation's `revit-dll` library, which has a proprietary licence, so the README describes the desktop builds as not wholly open source; the browser version does not include it. The Inventor reader, included in both versions, is also proprietary. The README further notes that large IFC files are slow in the browser.
