# OSArch.org

This repository contains the source for [OSArch.org](https://osarch.org/), the OSArch community news and events website.

The site is built with [Hugo](https://gohugo.io/) and uses the PaperMod theme with local OSArch layout and CSS customisations.

## Local Development

Install Hugo, then run:

```sh
hugo server -b http://localhost:1313/
```

The local site is usually available at:

```text
http://localhost:1313/
```

To build the static site:

```sh
hugo --cleanDestinationDir
```

## Content

Main content lives in:

- `content/posts/` for news posts
- `content/events/` for events
- `content/chat.md` and `content/subscribe.md` for static pages

Images and other static files live in:

- `static/uploads/`
- `static/logo.png`
- `static/favicon.ico`

## News Sources

OSArch monitors and aggregates news, releases, and events from community sources relevant to free software for the built environment. Common sources include:

- [FreeCAD Blog](https://blog.freecad.org/)
- [Speckle Events](https://speckle.systems/speckle-events/)
- [Speckle Blog](https://speckle.systems/blog)
- [OSArch Community](https://community.osarch.org/)
- [That Open People](https://people.thatopen.com/)
- [Blender News](https://www.blender.org/news/)

## Images

Use dated upload folders for images that belong to a specific post or event:

```text
static/uploads/YYYY/MM/lowercase-semantic-name-with-hyphens.jpg
```

Use `static/uploads/common/` for reusable images such as project logos, organisation logos, and other assets that may be referenced by multiple posts or events:

```text
static/uploads/common/blender-logo.png
```

Name image files with lowercase, semantic words separated by hyphens. Avoid spaces, underscores, generic names, and source filenames such as `image1.png`, `screenshot.png`, or `download.jpg`.

Before committing images, resize them so the largest dimension is no more than 800px unless there is a specific reason to keep a larger source. Optimise images after resizing:

```sh
magick input.png -resize '800x800>' static/uploads/common/example-logo.png
optipng -o2 static/uploads/common/example-logo.png
```

For JPEG images:

```sh
magick input.jpg -resize '800x800>' static/uploads/YYYY/MM/example-image.jpg
jpegoptim --strip-all static/uploads/YYYY/MM/example-image.jpg
```

## Adding A News Post

Create a new Markdown file in `content/posts/`.

Use a filename based on the publication date and slug:

```text
content/posts/YYYY-MM-DD-post-title.md
```

Use front matter like this:

```yaml
---
title: "Post title"
date: "YYYY-MM-DD HH:MM:SS"
draft: false
author: "Author Name"
description: "Short description for search engines, feeds, and social previews."
tags: ["Blender", "Sustainability"]
cover:
  image: "/uploads/YYYY/MM/image-name.jpg"
  alt: "Short image description"
  hiddenInSingle: false
  hiddenInList: false
---
```

Write the post body in Markdown. Prefer Markdown syntax for headings, links, images, lists, tables, and emphasis. Use raw HTML only when Markdown cannot represent the content cleanly.

If a post is written with AI assistance, keep it to a concise, fact-based summary
of no more than three paragraphs. Reference the primary source directly. Do not
add opinion or promotional language. Focus on the points of interest for the AEC
industry and for free software users, contributors, and projects.

## Adding An Event

Create a new Markdown file in `content/events/`.

Use a filename based on the event date and slug:

```text
content/events/YYYY-MM-DD-event-title.md
```

Use front matter like this:

```yaml
---
title: "Event title"
date: "YYYY-MM-DD HH:MM:SS"
draft: false
description: "Short event summary."
event_start: "YYYY-MM-DDTHH:MM:SSZ"
event_end: "YYYY-MM-DDTHH:MM:SSZ"
event_url: "https://example.org/event"
location: "Online"
---
```

Write the event details in Markdown. Events are shown on the events page and included in the generated calendar feed.

## Tags

Tags should be used consistently so visitors can subscribe to topic-specific feeds.
Do not invent new tags. Use only the Software Tags and Discipline Tags listed
below, except when a post is about a software project that is not already listed:
in that case, add the software name to the Software Tags list and use that exact
name in the post front matter.

### Software Tags

- acadrust
- Archipack
- BabylonJS
- BIMCraft
- bim-skills
- Bonsai
- BRL-CAD
- bSDD-Toolkit
- CAD Sketcher
- CADBase
- Castle Game Engine
- CGAL
- COMPAS
- ConstructCraft
- CreaBIM
- dotbim
- EnergyPlus
- Blender
- F3D
- FreeCAD
- GIMP
- Godot
- Hestia
- Hippo3D
- IFC Georeferencer
- IFCCAD
- IFClite
- ifcnext
- IfcSheet
- IfcOpenShell
- Inkscape
- Krita
- Ladybug Tools
- Lapin
- LibreCAD
- LibreDWG
- Ondsel Lens
- OpenAEC
- Open BIM Suite
- Open CAD Studio
- Open Frame Studio
- Open Planner Studio
- OpenFOAM
- OpenProject
- OpenSCAD
- OpenSeesPy
- OpenSKP
- Open Source Ecology
- pystran
- QCAD
- Radiance
- redcolumn
- Rodeo
- SAM Scheduler
- Speckle
- Steerline
- Sverchok
- ThatOpenPlatform
- Threadbare
- Tissue
- Topologic
- TrueDraft CAD
- VI-Suite
- Wanderer CAD
- Xeokit

### Discipline Tags

- Architecture
- Construction
- Structure
- Services
- Operations
- Sustainability

## Publishing

See [the news queue](NEWS_QUEUE.md) for drafts awaiting review and the next
newsletter trigger. Keep that list current when adding or publishing a draft.

Before publishing, run:

```sh
hugo --cleanDestinationDir
```

Check the generated site locally and commit the source files. The generated `public/` directory is build output and should not be committed unless the deployment process explicitly requires it.

## Newsletter Schedule

Send the next newsletter after 10 new published news posts. The shared checkpoint
is stored in `data/newsletter.toml`. The initial recorded cutoff is **FreeCAD
announces three grants for Q2 2026** (11 July 2026); the issue's send date is not
recorded. Consult the checkpoint file for the current cutoff.

Check the count without generating files:

```sh
python scripts/generate_newsletter.py --status
```

The generator also prints this status during normal generation. It counts posts
newer than the checkpoint and excludes drafts and future posts. Normal generation
still selects the latest 10 news posts; review the selection before sending.
Generating files does not send a newsletter or advance the checkpoint. After
sending an issue, update `last_included_post` to the newest post it included and
commit that change so everyone has the same cutoff. Keep the checkpoint post's
path current if it is renamed.

## Social Posting

Use `scripts/post_social.py` after a post is written and its cover image exists.
The script reads Hugo front matter, generates the canonical post URL, and uses
the post cover image and alt text where supported.

Social API credentials are stored locally in `.env.local`, which is ignored by
git. Do not commit real tokens. If credentials are missing or invalid, talk to
Dion Moult for API keys.

For Mastodon, the OSArch account is `https://fosstodon.org/@osarch`. The
Mastodon instance is hardcoded as `https://fosstodon.org`. The token needs
`write:statuses` and `write:media`, or the broader `write` scope. To dry-run:

```sh
scripts/post_social.py -p mastodon content/posts/YYYY-MM-DD-post-title.md
```

To post live to Mastodon:

```sh
scripts/post_social.py --live -p mastodon content/posts/YYYY-MM-DD-post-title.md
```

This uploads the cover image first, with the front matter `cover.alt` text, and
then publishes the status with the image attached.

LinkedIn company page posting is manual. LinkedIn's API requires
`w_organization_social`, which OSArch does not currently use. Do not try to use
LinkedIn API automation. Generate copy/paste text and the image path with:

```sh
scripts/post_social.py -p linkedin content/posts/YYYY-MM-DD-post-title.md
```

Copy the printed text into the OSArch LinkedIn company page post composer, attach
the printed image path, and use the printed alt text when LinkedIn allows alt
text entry.
Contributions and news submissions from the global AEC community are welcome via pull requests or the OSArch Community Forum.
OSArch has stopped using Twitter / X. Do not post there and do not add Twitter /
X credentials or automation.
