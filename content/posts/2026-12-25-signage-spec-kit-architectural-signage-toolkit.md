---
title: "signage-spec-kit publishes an MIT-licensed Python, JavaScript and DXF toolkit for architectural signage"
date: "2026-12-25 00:00:00"
lastmod: "2026-12-25 00:00:00"
slug: "signage-spec-kit-architectural-signage-toolkit"
draft: true
author: "haloforgesigns-coder"
description: "signage-spec-kit is an MIT-licensed collection of Python and JavaScript modules, parametric 3D/DXF blade-sign generators and SVG mounting diagrams for architectural signage specification."
tags: ["signage-spec-kit", "Architecture", "Construction"]
---
[signage-spec-kit](https://github.com/haloforgesigns-coder/signage-spec-kit) is an MIT-licensed repository of architectural signage sizing calculations, mounting diagrams and parametric CAD output scripts maintained by HaloForge Signs. Initial commits in December 2026 provide zero-dependency Python 3.8+ and JavaScript ESM modules alongside documentation for interior fit-out, storefront and commercial wayfinding specifications.

The calculation modules in [src/](https://github.com/haloforgesigns-coder/signage-spec-kit/tree/main/src) implement a 10:1 viewing-distance letter-height baseline (25 mm per 3 m or 1 inch per 10 ft, with a 45 mm minimum fabrication height), reception wall proportion checks (50% to 68% target fill), curved-wall sagitta edge-gap calculations (`s = R - sqrt(R^2 - (W / 2)^2)`), and width-based 12V DC LED load and driver reference tables. Both implementations share identical half-up rounding and input bounds (1.0–6.0 m wall width and 1.5–30.0 m viewing distance).

For CAD and fabrication workflows, [cad-spec-pack/generate_cad_spec_pack.py](https://github.com/haloforgesigns-coder/signage-spec-kit/blob/main/cad-spec-pack/generate_cad_spec_pack.py) generates 1:1 mm `.obj` meshes, binary `.stl` models and AutoCAD R12 `.dxf` 2D drawings for three blade-sign assemblies without external dependencies. The [diagrams/](https://github.com/haloforgesigns-coder/signage-spec-kit/tree/main/diagrams) directory also includes eight standalone MIT-licensed SVG cross-section and survey diagrams covering acoustic wood-slat walls, curved reception desks, polished stone surfaces, removable acrylic backings and channel-letter anatomy.
