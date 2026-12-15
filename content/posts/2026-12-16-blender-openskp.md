---
title: "OpenSKP brings SketchUp import and export to Blender"
date: "2026-12-16 09:07:35"
lastmod: "2026-12-16 09:07:35"
slug: "blender-openskp"
draft: false
author: "Moult"
description: "OpenSKP Import/Export reads and writes SketchUp files in Blender without the Trimble SDK, keeping components, tags, materials and textures in both directions."
tags: ["OpenSKP", "Blender", "Architecture"]
cover:
  image: "/uploads/common/blender-logo.png"
  alt: "Blender logo"
  hiddenInSingle: false
  hiddenInList: false
---
[OpenSKP Import/Export](https://github.com/iamahsanmehmood/blender-openskp) is a free software extension for Blender that reads and writes SketchUp `.skp` files without the Trimble SDK or a SketchUp installation. It is published on the [Blender Extensions Platform](https://extensions.blender.org/add-ons/openskp-import-export/), so it can be installed from Blender's preferences, and requires Blender 4.2.4 or later. The extension is GPL-3.0-or-later, while the bundled [OpenSKP](https://github.com/iamahsanmehmood/openskp) reader and writer remains MIT-licensed. It works independently of BIM add-ons, so any Blender workflow, including Bonsai, can use it through the normal import and export menus.

Import reads files from SketchUp 4 onwards. Repeated components and groups become collection instances or linked duplicates that share geometry between placements, and the SketchUp hierarchy can be kept as parented empties. Materials, opacity, textures and UV coordinates are imported, with separate front and back paint. Tags become collections with their visibility retained, scenes become cameras, and texts and linear dimensions can optionally be imported as annotations.

Export writes the SketchUp 2017 format, which opens in that version and every later one. Faces are written back whole, including holes, with only non-planar polygons triangulated. Collection instances, linked duplicates and imported hierarchies become SketchUp components and instances, so an imported model can be exported with its components intact. Collections become tags, and materials are written with their colour, opacity and texture images. Export does not yet write scenes, texts and dimensions, loose edges, soft and smooth edges, or the back paint of faces painted on both sides. The [project documentation](https://github.com/iamahsanmehmood/blender-openskp#what-carries-over) lists what carries over in each direction and the current [limitations](https://github.com/iamahsanmehmood/blender-openskp#limitations).
