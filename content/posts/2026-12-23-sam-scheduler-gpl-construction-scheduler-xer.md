---
title: "SAM Scheduler: a GPL-licensed construction scheduler that opens, edits and saves XER files"
date: "2026-12-23 00:00:00"
lastmod: "2026-12-23 00:00:00"
slug: "sam-scheduler-gpl-construction-scheduler-xer"
draft: true
author: "Moult"
description: "SAM Scheduler is a GPL-3.0 critical-path scheduler from Sam&Sain Software, written in Rust. It imports and exports XER, XML, Microsoft Project XML and MPX schedules, and includes resources, earned value and window analysis of delays."
tags: ["SAM Scheduler", "Construction"]
cover:
  image: "/uploads/2026/12/sam-scheduler-activities-gantt-chart.webp"
  alt: "SAM Scheduler Activities window for a footbridge sample project: a table of activities grouped by work breakdown structure with durations, dates and total float, beside a Gantt chart with logic lines and a data date line"
  hiddenInSingle: false
  hiddenInList: false
---
[SAM Scheduler](https://github.com/SamandSain/sam-scheduler) is a critical-path scheduler for construction planners, published under GPL-3.0 by Sam&Sain Software of Toronto. It is written in Rust and stores projects in a local SQLite workspace, with no account needed. It imports and exports XER files, a text format widely used to exchange construction schedules, along with the matching XML format, Microsoft Project XML, MPX, SDEF and XLSX. The developers [introduced it on the OSArch Community forum](https://community.osarch.org/thread/3938/p1) on 20 December 2026, saying that a schedule received from an owner or contractor can be checked and changed without a paid licence. The repository has been on GitHub since November 2026, and version 0.4.7 is dated 22 December 2026.

According to the README, the engine runs the forward and backward pass with all four relationship types and lags, constraints, calendars, progress with retained logic or progress override, total and free float, the longest path and multiple float paths. The application also covers resources and roles, costs, baselines, earned value and resource levelling, and has Gantt, WBS, network and Trace Logic views with PDF and report output. [Window Analysis](https://github.com/SamandSain/sam-scheduler/blob/main/docs/WINDOW-ANALYSIS.md) compares successive updates of a schedule and reports how far the forecast finish moved in each period and which activities moved it. SAM keeps the original bytes of each imported file, writes every export as a new file, and reports tables and columns it does not recognise. A command-line tool and an MCP server expose the same functions to scripts and AI agents, with each commit approved by a person.

Installers are provided for 64-bit Windows 10 and 11 and for Apple Silicon Macs, and are not yet code-signed. There is no Linux or Intel Mac download yet; Linux builds are on the roadmap. Native Microsoft Project .mpp files cannot be opened. The project lists the cases where its results still differ in a [known differences](https://github.com/SamandSain/sam-scheduler/blob/main/docs/known-differences.md) document, and a sample project can be [tried in the browser](https://cloud.samandsain.com/try/). More information is on the [project page](https://samandsain.com/sam-schedule).
