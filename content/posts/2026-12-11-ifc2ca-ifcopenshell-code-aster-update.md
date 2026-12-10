---
title: "ifc2ca updated in IfcOpenShell: structural IFC models run end to end in Code_Aster"
date: "2026-12-11 00:00:00"
lastmod: "2026-12-11 00:00:00"
slug: "ifc2ca-ifcopenshell-code-aster-update"
draft: true
author: "Moult"
description: "An update to ifc2ca, merged into IfcOpenShell on 6 December 2026, packages the IFC to Code_Aster converter with a command line interface and documentation, runs frame and shell models end to end, and reads the results back as CSV, JSON or IFC."
tags: ["IfcOpenShell", "Structure"]
cover:
  image: "/uploads/2026/12/ifc2ca-code-aster-displacement-result.webp"
  alt: "Displacement result of a small structural model from the IfcOpenShell analysis-models repository: a deformed slab on two columns and a wall, coloured from blue to red by displacement magnitude with a colour scale on the right"
  hiddenInSingle: false
  hiddenInList: false
---
ifc2ca, the IfcOpenShell tool that converts IFC structural analysis models for the free finite element solver [Code_Aster](https://code-aster.org), has been brought up to date in a [pull request](https://github.com/IfcOpenShell/IfcOpenShell/pull/10389) by Ioannis P. Christovasilis that was merged into the v0.9.0 branch on 6 December 2026. The tool is now a Python package laid out like IfcOpenShell's other tools, with a command line interface (`python -m ifc2ca`) and a [documentation page](https://docs.ifcopenshell.org/ifc2ca.html).

ifc2ca reads an `IfcStructuralAnalysisModel` with its members, connections, boundary conditions, loads, load cases and load combinations, materials and profiles, and writes a JSON description, a Salome meshing script and the Code_Aster command and export files. According to the pull request, frames and shells now run end to end and are tested against closed-form solutions, connections where members meet, cross or overlap are tied once so that larger models such as a full building solve, and a load case's self-weight coefficients load every member with its own weight. After a run, the tool checks the load conversion and the equilibrium of the solution for each load case, and reads displacements, internal forces and support reactions as CSV tables or JSON. The documentation adds that results can also be written into the IFC model as structural result groups.

The tests now run in IfcOpenShell's continuous integration; those that need Salome and Code_Aster are skipped on the runner and were run locally against the `simvia/code_aster:17.4.22` Docker image. The pull request also adds a workflow for publishing ifc2ca to PyPI; at the time of writing the package is not on PyPI and is installed from the IfcOpenShell source. Example models with their input and output files are in the [analysis-models](https://github.com/IfcOpenShell/analysis-models) repository.
