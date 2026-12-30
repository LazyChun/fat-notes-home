---
sidebar_position: 1
title: Quick Start
description: Create your first FatNotes workspace in a few minutes.
---

# Quick Start

This guide walks you through the basic setup and your first knowledge workspace. It takes about five minutes.

## 1. Download and install

Head to the <a href="/fat-notes-home/en/download">download page</a> for the current version, installer, and checksum. The download page always lists the latest build; if you already have an older version, use "Check for Updates" inside the app.

System requirements: Windows 10 or later with the WebView2 runtime (already included on most systems). Download the installer and follow the prompts—no extra environment setup needed. The first audio or video playback / transcode prepares ffmpeg in the background and shows download progress.

After install, open Help → About to see the current version, the AGPL notice, and links to the source repository and license. Source repository: [LazyChun/fat-notes](https://github.com/LazyChun/fat-notes).

## 2. Create a workspace

After launching FatNotes, choose a local folder as your workspace. The workspace is the root directory for your notes, assets, and settings; everything stays on your own computer.

Use a separate folder for each project, for example:

```text
D:\notes\            # daily workspace
D:\notes-study\      # study notes
```

## 3. Write your first note

Right-click in the explorer sidebar to create a Markdown document, then use headings, lists, code blocks, and links to structure your content:

```md
# My first FatNotes note

Today:

- Organize project resources
- Build a data dashboard
- Create an automation flow
```

FatNotes pages are built from blocks—beyond plain text you can insert tables, charts, terminals, diagrams, and 60+ other block types, all freely draggable.

## 4. Three things to try right away

- **Press `Ctrl + K`** to open the command palette: search files, run commands, and open AI chat from one place.
- **Build a data dashboard**: connect a SQLite database and turn a query into a chart. See [Data Dashboards](../guides/data-dashboard.md).
- **Create an automation flow**: for example, convert a Unix timestamp to readable time in one click. See [Workflow Automation](../guides/flow-automation.md).

## 5. Keep reading

- [Knowledge Workspace](../guides/knowledge-workspace.md): layout and content organization.
- [Functions](../guides/functions.md): turn a mini-app built on a page into a reusable function.
- [Feature Overview](../guides/features.md): the complete feature tour with screenshots.

:::info Active development
FatNotes is actively evolving. Features and interface details may change between releases.
:::
