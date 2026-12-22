---
title: "Manhattan in IFC: an openly licensed 1.7 GB IFC4X3 city model for testing viewers and tools"
date: "2026-12-23 00:00:00"
lastmod: "2026-12-23 00:00:00"
slug: "manhattan-ifc-open-city-model"
draft: true
author: "Moult"
description: "Louis Trümpler has published an IFC4X3 model of Manhattan with 244,350 products and about 34 million triangles, built from NYC Open Data and OpenStreetMap, with generators under MPL-2.0 and the database under ODbL."
tags: ["IFClite", "Architecture"]
cover:
  image: "/uploads/2026/12/manhattan-ifc-midtown-central-park-render.webp"
  alt: "Render of the Manhattan IFC model looking north over Midtown towards Central Park, with the Empire State Building in the foreground among blocks of blue, grey, orange and red towers"
  hiddenInSingle: false
  hiddenInList: false
---
Louis Trümpler has published [Manhattan in IFC](https://github.com/louistrue/manhattan-ifc), a model of the island as a single IFC4X3 file. The [release](https://github.com/louistrue/manhattan-ifc/releases/tag/v2.0.0), dated 18 December 2026, contains 244,350 products and about 34 million triangles in a 1.67 GB file. Besides buildings it includes streets, trees, 868 subway entrances with modelled links below ground, and more detailed studies of landmarks such as the Empire State Building, the Guggenheim Museum, Grand Central Terminal and the New York Public Library. The same model is available as 74 separate parts in a 481 MB archive, as individual landmark files, and as a later "Skyline" edition with revised towers. An HTML splitter that runs offline cuts custom selections from the full file by layer, name or area.

The city is built from public data, including NYC Open Data building footprints and 3D building survey, MTA track and entrance records, and OpenStreetMap. Geometry is written as `IfcTriangulatedFaceSet` in `IfcBuildingElementProxy` elements, in metres, with coordinates in EPSG:32618 less a fixed offset. The README describes the result as an architectural reconstruction: underground routes and many floor layouts are estimates, and it lists known discrepancies, including 124 subway accesses that need clearance review. The software is under MPL-2.0, the compiled database and its IFC exports under ODbL 1.0, and the original model artwork, renders and documentation under CC BY 4.0, with third-party credits in the [NOTICE file](https://github.com/louistrue/manhattan-ifc/blob/main/NOTICE.md).

The author states that he wrote no code. He directed AI coding agents, which researched the references, wrote the generators, built the model and checked the exports, and reports 2 hours 39 minutes from the first brief to the connected model. The model was written and read back with [IFClite](https://www.ifclite.com/), and every product was matched between the full file and the parts; the README notes that these checks cover inventory and decoding and do not measure interactive frame rate. A companion project made the same way, the [Eiffel Tower in IFC](https://github.com/louistrue/eiffel-tower-ifc), models the tower as 148,301 typed elements with no proxies and ships an IDS file with 58 specifications. Together they give developers of IFC software large public files for testing.
