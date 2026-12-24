---
title: "Steerline adds vehicle swept-path analysis to Open CAD Studio"
date: "2026-12-23 00:00:00"
lastmod: "2026-12-23 00:00:00"
slug: "steerline-swept-path-analysis-open-cad-studio"
draft: true
author: "Moult"
description: "Steerline is a GPL-3.0 plugin for Open CAD Studio that draws the swept path, wheel tracks and outline of a vehicle driven over a drawing, with a library of more than 250 vehicles whose dimensions cite published sources."
tags: ["Steerline", "Open CAD Studio", "Architecture"]
cover:
  image: "/uploads/2026/12/steerline-bus-swept-path-t-junction.webp"
  alt: "A street plan in Open CAD Studio where a 12 m city bus turns left at a T-junction, with Steerline drawing the swept path as a shaded band, the wheel tracks as green lines and the bus outline at the start, the corner and the end"
  hiddenInSingle: false
  hiddenInList: false
---
[Steerline](https://github.com/jespinolao/steerline) is a plugin for [Open CAD Studio](https://www.opencadstudio.com) that shows how a vehicle moves through a drawing. The user picks a vehicle and clicks its path on the plan, and Steerline draws the area the body sweeps, the wheel tracks and the vehicle outline as ordinary drawing entities on their own layers. It is intended for checking whether buses, trucks and machinery fit streets, intersections, ramps and yards. The plugin is licensed under GPL-3.0; version 1.0.0 was released on 1 December 2026 and version 1.0.4 followed on 9 December.

The library holds more than 250 vehicles, according to the README. They include design vehicles from published standards such as AASHTO in the United States, Spain's Norma 3.1-IC, Austroads in Australia and Sweden's VGU, as well as commercial buses, trucks and machines with manufacturer data, and users can define their own. Each dimension names the document it comes from. Steerline handles tractor-semitrailers, doubles and articulated buses, and steering types including rear-wheel steering, centre-articulated frames and skid steering. Vehicles can be driven forwards or in reverse in free, fixed-radius arc and straight modes, or with standard turn templates. A path can also be simulated at a given speed with superelevation and side friction, using friction tables based on national design guides, and viewed in 3D with vehicle models placed along it.

Steerline needs Open CAD Studio 2026.52 and is installed from the application's plugin manager by adding the repository address. Each release includes libraries for Windows, Linux and macOS on x86_64 and ARM; the README notes that it has been used inside Open CAD Studio on Windows and Linux, and has not yet been tried on macOS. The interface follows the language chosen in the application, with eleven languages available, and the [user guide](https://github.com/jespinolao/steerline/blob/main/docs/guide.md) is in English and Spanish.
