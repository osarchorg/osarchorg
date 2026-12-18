---
title: "Hestia: open-source BIM for residential design that runs in the browser"
date: "2026-12-19 00:00:00"
lastmod: "2026-12-19 00:00:00"
slug: "hestia-open-source-residential-bim-browser"
draft: true
author: "Moult"
description: "Hestia is an MIT-licensed BIM application for residential design with a Rust geometry kernel and WebGPU rendering. It runs in the browser or as a desktop application, derives drawings, schedules and sheets from one model, and exports IFC4, DXF, PDF and CSV."
tags: ["Hestia", "Architecture"]
cover:
  image: "/uploads/2026/12/hestia-two-storey-house-3d-view.webp"
  alt: "3D view in Hestia of a two-storey house with a flat roof, a glazed upper floor with a glass railing, a garage door and a paved driveway on a grassed lot"
  hiddenInSingle: false
  hiddenInList: false
---
[Hestia](https://github.com/engdennylsonsantos-cloud/Hestia) is a BIM application for residential architecture, published under the MIT licence. It runs [in the browser](https://www.hestiabim.com/app) without installation and as a desktop application for Windows and Linux, with an experimental macOS build. One model drives the floor plans, 3D view, sections, elevations, schedules, sheets and renders. According to the README, the geometry kernel is written in Rust and compiled to WebAssembly, separate from the interface, and the views are drawn with WebGPU, falling back to WebGL2. The repository has been on GitHub since October 2026.

The modelling tools cover multi-layer walls, floors, slabs, ceilings, roofs, columns, beams, footings, stairs, ramps, railings, pools, terrain platforms and lot boundaries, with types and instances so that editing a type updates every instance. Documentation includes floor, roof and area plans, sections, elevations, automatic dimensions, room labels, schedules and sheets from A0 to A4. The README lists IFC4, DXF, vector PDF and CSV as export formats. Plugins packaged as `.hestiapkg` files can add commands, checks, schedules, importers and exporters, with each permission granted by the user.

Version 0.2.9, released on 16 December 2026, added drawing directly in 3D, section and elevation views, building services organised by discipline (hydraulic, electrical, fire prevention and HVAC), terrain cut and fill, curtain walls, a sheet title block editor, and changes to rendering. The interface is available in seven languages, including English and Portuguese, and the technical documentation in the repository is written mainly in Portuguese. More information is on the [project site](https://www.hestiabim.com).
