---
title: "OSArch Community forum moves to Threadbare, an AGPL forum written for it"
date: "2026-12-19 00:00:00"
lastmod: "2026-12-19 00:00:00"
slug: "osarch-forum-moves-to-threadbare"
draft: true
author: "Moult"
description: "On 16 December 2026 the OSArch Community forum moved from Vanilla to Threadbare, a small AGPL-licensed PHP and SQLite forum. Members need to reset their password, thread addresses have changed, and there are no private messages."
tags: ["Threadbare"]
cover:
  image: "/uploads/2026/12/osarch-community-forum-threadbare-home.webp"
  alt: "Home page of the OSArch Community forum running Threadbare, with a navigation bar, a search box and a plain list of recent threads with their authors and reply counts"
  hiddenInSingle: false
  hiddenInList: false
---
The [OSArch Community forum](https://community.osarch.org/) moved from Vanilla to [Threadbare](https://github.com/Moult/threadbare) on 16 December 2026. The move was first raised in April 2025, after Vanilla's owner ended its open source edition, and was [discussed again during 2026](https://community.osarch.org/thread/2898/p1) along with the security and maintenance load of the software OSArch hosts itself. Threads, posts and accounts were carried over.

Members need to do one thing: passwords could not be migrated, so use the "Forgot?" link on the [login page](https://community.osarch.org/login) to set a new one before signing in. Thread addresses have changed from `/discussion/` to `/thread/`; links to the old addresses redirect to the new ones. Threadbare has no private messages. According to the migration thread, existing private messages have not been lost, but they cannot currently be read in the forum. Posts from new accounts are held until an administrator approves them.

Threadbare is free software under the AGPL-3.0-or-later licence, written by Dion Moult. Its README describes it as a frugal forum: a PHP application with a SQLite database, threads with tags instead of categories, Markdown posts, file uploads, email notifications and user mentions, and pages that work without JavaScript. Bruno Postle helped prepare it for production use. Feature requests and problems are being collected in the [migration thread](https://community.osarch.org/thread/2898/p3), and the source code is on [GitHub](https://github.com/Moult/threadbare).
