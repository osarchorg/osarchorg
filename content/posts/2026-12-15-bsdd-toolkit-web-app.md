---
title: "bSDD-Toolkit becomes a browser app for editing buildingSMART Data Dictionary content"
date: "2026-12-15 00:00:00"
lastmod: "2026-12-15 00:00:00"
slug: "bsdd-toolkit-web-app"
draft: true
author: "Moult"
description: "The MIT-licensed bSDD-Toolkit, a desktop editor for buildingSMART Data Dictionary JSON, now has a web application for editing dictionaries together in the browser, hosted at bsdd-toolkit.de and self-hostable with Docker."
tags: ["bSDD-Toolkit"]
cover:
  image: "/uploads/2026/12/bsdd-toolkit-web-app-start-page.webp"
  alt: "Start page of the bSDD Toolkit web app with options to start a new dictionary, open a bSDD JSON file, download a published dictionary from bSDD, and a note that every dictionary gets its own link for editing together"
  hiddenInSingle: false
  hiddenInList: false
---
[bSDD-Toolkit](https://github.com/c-mellueh/bSDD-Toolkit) is an MIT-licensed project by Christoph Mellüh for creating, validating and editing dictionaries in the JSON format of the buildingSMART Data Dictionary (bSDD). It started as a Python data model and a PySide6 desktop editor. The repository now also contains a web application, with a FastAPI backend and a React frontend, that the README describes as offering the same functionality as the desktop editor in the browser. A [hosted instance](https://bsdd-toolkit.de/) is available without an account, and the application can be self-hosted with Docker Compose. The web application is versioned separately from the desktop editor; its version 0.2.4 was tagged on 11 December 2026.

In the web application a dictionary can be started empty, opened from a bSDD JSON file or downloaded from bSDD. Each dictionary gets its own link, and everyone who has the link edits it together in real time, with per-user undo and redo. There are no user accounts: access is by link, with an optional password, and a separate read-only link allows browsing, searching and exporting without changes. The editor covers classes, properties, property sets, allowed values and relations, Groups of Properties, and Level of Information Need according to ISO 7817-3. Exports include Excel, IDS, ISO 23386, ISO 7817-3 and Revit. A graph viewer shows the relations between classes and properties, and a Python shell runs in the visitor's browser on a local copy of the dictionary.

Dictionaries are stored on the server as plain bSDD JSON files. The README notes that without a password anyone with a link can open a dictionary, and that an installation reachable over a network should be served over HTTPS. Downloading a complete dictionary from bSDD in one request requires the operator of an installation to register it with buildingSMART; without that, dictionaries are loaded through the public bSDD API class by class, or opened from a downloaded file.
