---
title: "Structural CAD Analyzer reviews structural DWG and DXF drawing geometry"
date: "2026-12-17 00:00:00"
draft: true
author: "Uğur Serhan Apak"
description: "Structural CAD Analyzer is a MIT-licensed beta desktop tool for reviewing structural drawing geometry in DWG and DXF files."
tags: ["Structural CAD Analyzer", "Structure"]
cover:
  image: "/uploads/2026/12/structural-cad-analyzer-interface.png"
  alt: "Structural CAD Analyzer beta desktop interface showing a structural drawing with source layers and analysis results"
  hiddenInSingle: false
  hiddenInList: false
---

[Structural CAD Analyzer (SCA)](https://github.com/serhanapak/pafta_araci) is a MIT-licensed beta desktop application for geometric review of reinforced-concrete structural DWG and DXF drawings. It identifies columns, wall candidates, beams and grid axes from drawing geometry, while retaining source entity handles and INSERT chains so reported elements can be traced back to the source file. Its unit gate compares drawing metadata with measured geometry and can stop for an explicit unit choice or two-point calibration; the current beta is `0.2.2-beta.2`.

The project also checks drawn beam widths against section labels and can suggest a drawing scale from labels when the evidence is sufficient. These are geometry reviews, not structural analysis, code-compliance certification or a safety assessment. The interface, engine messages and guides support Turkish, English, German, French, Italian, Spanish and Swedish. A Windows test package is documented; the repository also documents source installation on macOS and Linux. The developer, Uğur Serhan Apak, is a civil-engineering student at Karadeniz Technical University.

Source code and beta distribution details are available on [GitHub](https://github.com/serhanapak/pafta_araci), with a [project website](https://serhanapak.github.io/pafta_araci/). The software is also archived and citable through its [DOI record](https://doi.org/10.6084/m9.figshare.35325967). This draft was prepared with AI assistance from those primary sources and remains subject to editorial review.
