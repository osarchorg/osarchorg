---
title: "GLB Budget checks GLB asset budgets before browser delivery"
date: "2026-12-30 00:00:00"
lastmod: "2026-12-31 00:00:00"
slug: "glb-budget-web-3d-asset-budgets"
draft: true
author: "Benjamin Quinn Giroud (Voythia)"
description: "An MIT-licensed browser and CLI preflight checks configurable asset budgets for GLB files used in web-based architectural visualization."
tags: ["GLB Budget", "Blender", "Architecture"]
cover:
  image: "/uploads/2026/12/glb-budget-inspector-osarch.jpg"
  alt: "GLB Budget browser interface displaying asset-budget checks for a synthetic 3D model"
  hiddenInSingle: false
  hiddenInList: false
---
Voythia's [GLB Budget v0.1.2](https://github.com/Jambenni/voythia-glb-budget) is an experimental MIT-licensed local preflight utility for binary glTF (GLB) assets. Its browser interface and Node.js command-line tool inspect file length, estimated triangle counts, declared embedded image bytes and external resource references against configurable thresholds. Models remain local to the inspector. This can complement Blender exports for interactive architectural visualization and building-component previews.

The [evaluation kit](https://voythia.com/outils/glb-budget/web/evaluation.html) provides synthetic GLB samples and a repeatable comparison workflow. The repository documents measurement definitions and automated tests, including malformed-input cases. Version 0.1.2 separates triangles stored in mesh definitions from estimates across ordinary mesh-node references in the selected scene. A synthetic one-triangle mesh reused by two nodes illustrates the distinction (one stored triangle, two scene triangles); GPU instancing extensions are not expanded. It suggests comparison with the official [Khronos glTF Validator](https://github.com/KhronosGroup/glTF-Validator) and loader counters. The supplied tests are maintainer-produced, not independent technical evaluations.

The illustrative default thresholds are not universal device limits. The inspector does not assess rendered frame rate, loading latency, decoded GPU memory, complete glTF conformance or IFC/BIM semantics. This contribution is from the project's maintainer; independent technical evaluation and corrections are welcome.
