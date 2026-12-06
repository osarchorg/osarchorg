---
title: "FreeCAD 26.3 released, the first version on a calendar-based schedule"
date: "2026-12-07 00:00:00"
lastmod: "2026-12-07 00:00:00"
slug: "freecad-26-3-released"
draft: true
author: "Moult"
description: "FreeCAD 26.3 follows 1.1 and starts a schedule of three releases a year with calendar-based version numbers. It adds multi-document editing, background recomputes, Mass Properties, and new BIM Covering and Report tools."
tags: ["FreeCAD", "Architecture", "Structure", "Services"]
cover:
  image: "/uploads/2026/12/freecad-26-3-release-banner.webp"
  alt: "FreeCAD release banner with the FreeCAD logo and the words Version 26.3 Released over faded views of a sketch, a threaded hole and outlined text"
  hiddenInSingle: false
  hiddenInList: false
---
[FreeCAD 26.3](https://www.freecad.org/news/freecad-26-3-is-out/) was released on 3 December 2026. It is the first release on the project's new schedule of three releases per year with calendar-based version numbers: 26.3 directly follows 1.1, no versions were skipped, and the next release will be 27.1.

In the core, several documents can now be edited at the same time, each with its own tasks and undo history, so switching documents no longer requires finishing the current task first. Recomputes are atomic and run in the background, which keeps large models responsive. A new Mass Properties command reports volume, mass, surface area, centre of gravity and inertia for parts and assemblies, taking materials into account. Other additions include pattern tools, cosmetic threads and a parametric defeaturing tool in Part Design, an experimental text tool in Sketcher, Snapshots and a Rigid Group joint in Assembly, 3+2 machining on tilted work planes in CAM, automatic hexahedral meshing in FEM, and faster drawing in TechDraw. FreeCAD now builds against OpenCASCADE 8 while remaining compatible with OpenCASCADE 7, and addons can use the toponaming API.

For AEC users, the BIM workbench gains a Covering command that applies finishes such as flooring and ceiling tiles to existing geometry, a Report tool with an SQL-like query language, and Trimex support for walls, pipes and structures. The project notes that some defaults and behaviours have changed and recommends reading the [full release notes](https://wiki.freecad.org/Release_notes_26.3) and starting with a fresh configuration. The [release on GitHub](https://github.com/FreeCAD/FreeCAD/releases/tag/26.3) lists the highlights per workbench, and builds are available from the [download page](https://www.freecad.org/download/).
