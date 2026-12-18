---
title: "Lapin: an MIT-licensed BIM modeller built natively on the IFC schema"
date: "2026-12-19 00:00:00"
lastmod: "2026-12-19 00:00:00"
slug: "lapin-mit-bim-modeller-native-ifc"
draft: true
author: "Moult"
description: "Lapin is an MIT-licensed BIM authoring application from Ciuntuc BIM Studio that holds its model as IFC. It has a C# engine with its own geometry kernel, runs on Windows, macOS, Linux and in the browser, and exports IFC4 and IFC4X3."
tags: ["Lapin", "Architecture", "Structure"]
cover:
  image: "/uploads/2026/12/lapin-workspace-ground-floor-plan.webp"
  alt: "Lapin workspace with numbered callouts on its parts: a ribbon of drafting tools, a project browser with levels, plans, sections and sheets, a ground floor plan of two rooms with a door and windows, and a properties panel"
  hiddenInSingle: false
  hiddenInList: false
---
[Lapin](https://github.com/Ciuntuc-BIM-Studio/lapin) is a BIM authoring application for architects and engineers, published by Ciuntuc BIM Studio under the MIT licence. Its README describes it as a classic modeller on the IFC schema: an engine written in C# on .NET 10 holds the IFC model and derives geometry with its own B-rep kernel, using the manifold library for booleans, while the interface is built with React, TypeScript and three.js in a Tauri window. The repository has been on GitHub since October 2026. The [project site](https://lapinbim.com/) offers builds for Windows, macOS and Linux and a version that runs in the browser, and lists version 0.1.3507, dated 17 December 2026, as current.

Walls, floors, roofs, doors and windows are drawn in plan, and Lapin builds the 3D model, sections, elevations and sheets from them, with output to PDF and DXF. The application is divided into modules, and the site lists 20 of them, including architecture, structure, structural analysis, MEP, steel, wood, planning, cost, clash detection and Python scripting. According to the [import and export guide](https://lapinbim.com/docs/import-export.html), the model can be exported as IFC4 or IFC4X3, as well as That Open's Fragments format and STEP. When an IFC file from another program is imported, walls, floors, columns, beams, footings, doors and windows that Lapin recognises become editable elements, and everything else is kept as a reference with its class and properties and is written back unchanged on export.

The project calls itself helpware: the README says Lapin is free, takes no donations, and encourages people it helps to help someone else, while noting that this is a request and not a licence condition. The source code is in the [repository](https://github.com/Ciuntuc-BIM-Studio/lapin), and a [user guide](https://lapinbim.com/docs/) is published on the project site.
