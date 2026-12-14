---
title: "ifcnext: an LGPL IFC toolkit in Rust that memory-maps models instead of loading them"
date: "2026-12-15 00:00:00"
lastmod: "2026-12-15 00:00:00"
slug: "ifcnext-lgpl-rust-ifc-toolkit"
draft: true
author: "Moult"
description: "ifcnext is an LGPL-3.0-or-later Rust library and command-line tool that reads, queries, meshes, creates and edits IFC2x3, IFC4 and IFC4x3 models, with bindings for 12 languages, a WebAssembly build and an MCP server."
tags: ["ifcnext"]
cover:
  image: "/uploads/2026/12/ifcnext-rust-engine-overview-diagram.webp"
  alt: "Diagram from the ifcnext README: an IFC model goes into one Rust engine that parses, queries, meshes and writes it behind one C ABI, and is used from AI agents through MCP, 12 SDKs, an HTTP API, the command line and the browser through WebAssembly"
  hiddenInSingle: false
  hiddenInList: false
---
[ifcnext](https://github.com/chuongmep/ifc-next) is a new free software toolkit for IFC models, written in Rust by Chuong Ho and published under the LGPL-3.0-or-later licence. The repository has been on GitHub since 8 December 2026, and version 0.3.0 was released on 13 December 2026. The README describes it as an independent implementation that is not affiliated with IfcOpenShell and shares no code with it. It memory-maps the IFC file instead of loading it into memory and uses its own geometry kernel instead of OpenCASCADE.

The project is one native library and a command-line tool. It reads IFC2x3, IFC4 and IFC4x3, queries properties, quantities and the spatial structure, meshes geometry, and converts models to formats including CSV, Excel, SQLite, Parquet, glTF, OBJ, STL and USD. It can also create new IFC files with building elements, edit existing files while holding only the changes in memory, and check models against buildingSMART IDS 1.0 files or user-defined rules. The same library is wrapped by bindings for 12 languages, including Python, JavaScript, .NET, C and C++, Java and Go, by a WebAssembly build for the browser, by an HTTP server, and by an MCP server that lets AI agents query models and, when write access is enabled, edit them. Packages are published on PyPI, npm, NuGet, crates.io and RubyGems, and the [documentation](https://ifcnext.org/) is available in English, Vietnamese, Chinese and Japanese.

The README publishes the author's own benchmark against IfcOpenShell 0.9 and IFClite on a 34 MB Revit MEP model, in which ifcnext opens the file in 0.024 seconds and meshes all geometry in 0.16 seconds, with the scripts to reproduce it in the repository. These figures have not been independently verified. The author states that ifcnext is not trying to replace the IfcOpenShell ecosystem: it does not cover 2D drawings, BCF or EXPRESS rule checks, and its IFC creation is limited to building elements rather than the full schema. The project is at version 0.x, with breaking changes possible between minor versions, and the author asks for real IFC files that fail to parse or mesh as the most useful contribution.
