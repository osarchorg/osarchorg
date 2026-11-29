---
title: "redcolumn: an open-source PDF markup and takeoff tool for construction drawings"
date: "2026-11-30 00:00:00"
lastmod: "2026-11-30 00:00:00"
slug: "redcolumn-open-source-pdf-markup-takeoff"
draft: true
author: "Moult"
description: "redcolumn is an Apache-2.0 PDF markup, measurement and takeoff application for construction drawings that runs in the browser or on the desktop and keeps documents on the user's device."
tags: ["redcolumn", "Construction"]
cover:
  image: "/uploads/2026/11/redcolumn-compare-revisions.webp"
  alt: "redcolumn comparing two revisions of a floor plan, with a drawing set list on the left, changes clouded in red on both sheets and a Compare Results panel listing 17 differences"
  hiddenInSingle: false
  hiddenInList: false
---
[redcolumn](https://github.com/ColbyGallagher/redcolumn) is a free software application for marking up and measuring construction drawings in PDF. Developed by Colby Gallagher and published under the Apache License 2.0, it has been on GitHub since October 2026 and reached version 0.1.24 on 28 November 2026. It runs [in the browser](https://redcolumn-web.vercel.app/) or as a desktop application for Windows, macOS and Linux, and needs no account, licence key or subscription. Documents are processed on the user's device, with PDFs rendered by PDFium compiled to WebAssembly.

Markups are saved as standard PDF annotations, and the project tests them for round trips with Bluebeam Revu; it also reads and writes Revu tool sets, line styles, hatch sets and markup-list profiles. Beyond markup, redcolumn has CAD-style editing commands such as offset, trim, extend, fillet and array that act on markups and measurements. Takeoff uses assemblies, in which formulas turn one measurement into material quantities with waste allowances and optional unit costs, totalled by item, assembly or page.

Other tools work across a drawing set: comparing and overlaying revisions, outlining rooms with Smart Fill, counting repeated symbols, grouping the sheets of several PDF files into one set, and replacing sheets with new revisions while keeping their markups. Document tools include OCR, redaction, digital signatures and batch processing. Shared sessions and projects through the user's own OneDrive are marked experimental, and the desktop application includes an optional local MCP server that lets an AI client read the open drawing and propose takeoffs for the user to approve.
