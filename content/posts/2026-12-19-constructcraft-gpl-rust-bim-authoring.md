---
title: "ConstructCraft: a GPL-licensed BIM authoring application in Rust with IFC import and export"
date: "2026-12-19 00:00:00"
lastmod: "2026-12-19 00:00:00"
slug: "constructcraft-gpl-rust-bim-authoring"
draft: true
author: "Moult"
description: "ConstructCraft is a GPL-3.0-or-later desktop BIM application written in Rust. Plans, sections, schedules and sheets are derived from one parametric model, with architecture, structure and building services tools, IFC4 export, and IFC2X3 and IFC4 import."
tags: ["ConstructCraft", "Architecture", "Structure", "Services"]
cover:
  image: "/uploads/2026/12/constructcraft-floor-plan-and-3d-view.webp"
  alt: "ConstructCraft window with a ribbon of modelling tools, a project browser and properties palette, a floor plan with grids, and a 3D view of a three-storey building on its site"
  hiddenInSingle: false
  hiddenInList: false
---
[ConstructCraft](https://github.com/francisreboucas/constructcraft) is a desktop BIM authoring application written in Rust by Francis Rebouças and published under the GPL-3.0-or-later licence. The repository has been on GitHub since October 2026, and the project was called ConstructCAD until it was renamed. A single parametric model is the source for floor and ceiling plans, sections, elevations, 3D views, legends, schedules and sheets, which update after each change. Installers are provided for Windows, macOS and Linux from the [project site](https://constructcraft.net) and the GitHub releases.

The README lists walls with automatic joins, hosted doors and windows, floors, ceilings, roofs, stairs, railings and rooms; structural columns, beams, foundations, trusses and reinforcement with a steel schedule; and building services with pipe and conduit networks, derived fittings, sizing of drains, water pipes and electrical circuits, and panel diagrams. Sheets export to vector PDF and SVG, and views to DXF. IFC4 export is written by the project's own STEP writer, and IFC2X3 and IFC4 files can be imported: walls, doors, windows, slabs, roofs, spaces, columns and beams become native elements where their geometry allows, and other objects come in as generic components that keep their IFC class, property sets and geometry. DWG and DXF files can be used as underlays, and SketchUp files can be imported as components.

Every operation is also available as a named command with JSON parameters, through the `ccad` command line tool, Lua and Python scripts, plugins, and an MCP server for AI agents. The interface follows the ribbon, properties palette and project browser conventions of existing desktop BIM tools and is translated into 13 languages. Version 0.17.0, released on 11 December 2026, added property lines, room separation lines, crop regions, and Python scripts and plugins, among other changes. The [repository](https://github.com/francisreboucas/constructcraft) has the source code, example projects and documentation.
