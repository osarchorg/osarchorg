---
title: "Rodeo: an AGPL browser CAD and BIM editor that reads IFC, Revit, Archicad and DWG files"
date: "2026-12-07 00:00:00"
lastmod: "2026-12-07 00:00:00"
slug: "rodeo-agpl-browser-cad-bim-editor"
draft: true
author: "Moult"
description: "Rodeo is an AGPL-3.0 CAD application for 2D drafting and 3D modelling that runs in the browser and as a desktop app. It reads and writes IFC and Vectorworks files and reads DWG, Revit, Archicad, SketchUp and Rhino files locally."
tags: ["Rodeo", "OpenSKP", "Architecture"]
cover:
  image: "/uploads/2026/12/rodeo-editor-ifc-house-path-traced.webp"
  alt: "The Rodeo editor in a browser showing a path-traced 3D view of a house with an orange roof, opened from the AC20-FZK-Haus IFC model, with the Render palette of scene presets, sky and sun settings on the right"
  hiddenInSingle: false
  hiddenInList: false
---
[Rodeo](https://github.com/rodeobuild/rodeo) is a free software CAD application for 2D drafting, 3D modelling, sheets and rendering that runs in a browser tab and as a desktop app for Linux, macOS and Windows. It is developed by Cal Bass and published under the AGPL-3.0 licence. The repository has been on GitHub since November 2026, desktop version 0.3.0 was released on 1 December 2026, and the author [introduced the project on the OSArch forum](https://community.osarch.org/discussion/3869/rodeo-agpl-browser-cad-bim-editor-for-ifc-revit-archicad-dwg-vectorworks-sketchup-and-rhino) the same day. A [hosted editor](https://app.rodeo.build) can be used without an account, and the [project site](https://rodeo.build) has a guide and tutorials.

The project's focus is file interoperability. According to the README, Rodeo opens 33 file formats and saves 23. IFC2x3, IFC4 and IFC4x3 are read with property sets through web-ifc and can be written, Revit files are read through rvt-rs, and SketchUp files are read and written through [OpenSKP](https://github.com/iamahsanmehmood/openskp). DWG and Archicad files are read by readers written for Rodeo, and Vectorworks `.vwx` files are read and written through a reverse-engineered model of the format, a part of the project previously named openvwx. The readers run in the browser, so files are not uploaded, and a converter is available on the website and as a command-line tool, for example to convert a Revit file to IFC. The editor itself has walls, doors and windows, slabs, spaces, schedules, sheets and viewports, site context from OpenStreetMap, sun and shadow studies and path-traced rendering.

The project is at an early stage. The README states that Vectorworks files written by Rodeo have not yet been opened in Vectorworks itself and advises keeping originals, and what is known about each format and version is tracked in public ledgers in the repository. The author is asking for people with Revit, Archicad or an IFC checker to open Rodeo's IFC exports and report problems, for test files of format versions not yet covered, and for suggestions on which free software tools it should connect to, naming Bonsai and Speckle.
