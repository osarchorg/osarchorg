---
title: "bim-skills: an MIT-licensed collection of AI agent skills for IFC, IDS, BCF and BIM coordination"
date: "2026-12-19 00:00:00"
lastmod: "2026-12-19 00:00:00"
slug: "bim-skills-ai-agent-skills-ifc-ids-bcf"
draft: true
author: "Moult"
description: "bim-skills is an MIT-licensed set of more than 140 skills in the open Agent Skills format, grouped into 16 plugins. It covers querying and editing IFC with IfcOpenShell, IDS authoring, BCF, clash detection and model checks, alongside skills for proprietary BIM tools."
tags: ["bim-skills", "IfcOpenShell"]
cover:
  image: "/uploads/2026/12/bim-skills-plugin-groups-banner.webp"
  alt: "bim-skills banner: a drawing of a three-storey building connected to labels for the modeling, design, coordination, data, construction, operations, programming and management plugins, with the text 140+ skills, any AI agent, open standards"
  hiddenInSingle: false
  hiddenInList: false
---
[bim-skills](https://github.com/chuongmep/bim-skills) is a collection of skills for AI coding agents that work on BIM tasks, published under the MIT licence by Chuong Ho, who also develops [ifcnext](https://github.com/chuongmep/ifc-next). The skills use the open [Agent Skills](https://agentskills.io) format, in which a skill is a folder of instructions and scripts that an agent loads when a task calls for it, so they can be installed in several agents, including Claude Code, Codex, Cursor, Gemini CLI, Copilot and OpenCode. The repository was created on 16 December 2026, and version 0.10.1 followed a day later.

The README lists more than 140 skills in 16 plugins. The data plugin covers querying, editing and creating IFC with IfcOpenShell, writing IDS files that are checked against the schema, exchanging issues as BCF 2.1, converting IFC to SQLite, and working with Speckle. The coordination plugin covers model health checks, IDS validation, clash detection and triage, and a scored QA/QC report. Other plugins cover ISO 19650 information management, quantity takeoff and 4D and 5D links, COBie and facility management data, IFC 4.3 alignments and georeferencing, and energy and embodied carbon analysis. The modelling plugin includes Bonsai, Blender and FreeCAD.

Much of the collection targets proprietary software, including Revit, AutoCAD, Civil 3D, Archicad, Tekla and the Autodesk Platform Services APIs, and several plugins cover general office work such as documents, IT administration, recruitment and marketing. The changelog for version 0.10.1 lists fixes from an audit of the previous version and a suite of 1,242 tests. The README notes that the skills support professional judgement and do not replace it, and that results should be checked against contract requirements and local regulations.
