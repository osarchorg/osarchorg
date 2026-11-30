---
title: "Open Frame Studio: open-source window frame design with IFC export from the OpenAEC Foundation"
date: "2026-12-01 00:00:00"
lastmod: "2026-12-01 00:00:00"
slug: "open-frame-studio-window-frame-design-ifc"
draft: true
author: "Moult"
description: "Open Frame Studio is a beta desktop application from the OpenAEC Foundation for designing and documenting window and door frames, with workshop drawings, cutting lists and a limited IFC4 export."
tags: ["Open Frame Studio", "OpenAEC", "Construction"]
cover:
  image: "/uploads/2026/12/open-frame-studio-2d-editor.webp"
  alt: "Open Frame Studio 2D editor in its dark theme showing a dimensioned double tilt-and-turn window frame of 1800 by 1500 mm in meranti, with a ribbon of frame templates above and frame, colour and profile properties on the right"
  hiddenInSingle: false
  hiddenInList: false
---
[Open Frame Studio](https://github.com/OpenAEC-Foundation/open-frame-studio) is a desktop application from the OpenAEC Foundation for designing, documenting and exchanging window and door frames. It is aimed at the Dutch construction supply chain, and its README and release notes are mostly in Dutch, while the interface is available in Dutch, English, German and Turkish. The repository has been public since April 2026, and version 2026.48.6 was released on 27 November 2026 with installers for Windows, macOS and Linux. The application is built with Tauri and Svelte on a Rust core.

Frames are drawn in a 2D editor with grid subdivision, dimension lines and templates for common Dutch frame types, alongside a profile cross-section editor, a 3D viewer and example profile libraries for timber, aluminium, PVC and timber-aluminium. Outputs include DXF drawings, A3 workshop drawings, window schedules as PDF and Excel, and cutting lists. The IFC4 export is marked beta: the detailed export currently accepts rectangular frames with fixed glazing, and frames can also be sent to Blender and Bonsai over a local socket connection.

The project describes the current releases as a beta for design and BIM exchange trials, not validated for manufacturer costing, standards declarations or machine control. The README also notes that the repository's licence statements are inconsistent, with the `LICENSE` file giving CC BY-SA 4.0 and the Cargo metadata giving AGPL-3.0, and that the project owner still has to confirm the intended licence.
