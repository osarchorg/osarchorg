---
title: "Bonsai gains interactive editing of road and rail alignments on a development branch"
date: "2026-12-19 00:00:00"
lastmod: "2026-12-19 00:00:00"
slug: "bonsai-interactive-road-rail-alignment-editing"
draft: true
author: "Moult"
description: "Rick Brice has published a development branch of Bonsai and IfcOpenShell with interactive editing of horizontal, vertical and cant alignments for roads and railways in IFC 4.3. It is not yet merged, and he is asking for feedback."
tags: ["Bonsai", "IfcOpenShell"]
cover:
  image: "/uploads/2026/12/bonsai-alignment-editing-plan-and-vertical-profile.webp"
  alt: "Bonsai in Blender showing road alignments in plan above a vertical profile view with labelled curve points, stations and elevations, and the Alignments panel listing vertical segments with their grades"
  hiddenInSingle: false
  hiddenInList: false
---
Rick Brice has [described on the OSArch forum](https://community.osarch.org/thread/3931/p1) a set of features for editing road and rail alignments interactively in Bonsai. A horizontal alignment can be drawn by clicking points of intersection (PIs) with snapping, or by typing distances and angles, including quadrant bearings and deflections, or it can be imported from a CSV file. Curves at each PI can be circular or combined with transition spirals from the clothoid, cubic, Helmert, Bloss, cosine and sine families, and compound and reverse curves are supported. PIs can be dragged, inserted and deleted, or edited in a table of eastings and northings. Stationing supports station equations, and key points such as P.C., P.T., T.S. and S.T. are generated as named referents that update after edits. Alignments can also be defined as 2D or 3D polylines or as offset curves.

For vertical alignments, a profile view docks below the 3D viewport with adjustable vertical exaggeration. Vertical PIs are placed by clicking or by typing any two of elevation, slope and distance along, and parabolic vertical curves are set by curve length. Several vertical alignments can share one horizontal alignment. For railways, a cant layout can be generated from a single cant value, with transitions that follow the horizontal spiral type and update when the horizontal alignment changes. The work adds functions to the IfcOpenShell alignment API, including a solver for the PI method that reports when a curve does not fit between its tangents. Segment GlobalIds are kept through edits, and according to the post, applying changes to an 800-segment layout dropped from 8.2 to 1.6 seconds.

The work is on the [`rab_infrastructure` branch](https://github.com/IfcOpenShell/IfcOpenShell/tree/rab_infrastructure) of the IfcOpenShell repository and has not been merged into the main `v0.9.0` development branch. In the thread, Brice says he is looking for feedback first, and that whether it belongs in v0.9.0 should be a community decision. Trying it requires a [development installation of Bonsai](https://docs.bonsaibim.org/studio-unstable/guides/development/installation.html) with that branch checked out; a forum member has also added the branch to the community [BonsaiPR builds](https://github.com/OpeningDesign/bonsaiPR/releases). Feedback can be given in the [forum thread](https://community.osarch.org/thread/3931/p1).
