---
sidebar_position: 10
title: Others
sidebar_label: Others
description: "FatNotes Other components: Image, Video, IFrame, QR Code, Clock Task and Screen Task."
---

# Others

> "Others" holds **media display and automation**. Place media with Image / Video / IFrame / QR Code, and automate with Clock Task and Screen Task. Text, Markdown and Rich Text now live in the [Document](./office.md) category.

## Category at a glance

| Block | Kind | Typical use |
| --- | --- | --- |
| **Image** | Media | Screenshots, diagrams, covers |
| **Video** | Media | Demos, tutorials |
| **IFrame** | Embed | External pages or internal systems |
| **QR Code** | Generated | Encode a link or text |
| **Clock Task** | Automation | Trigger refreshes, notices, linkages on a schedule |
| **Screen Task** | Automation | Orchestrate screen, mouse and keyboard actions |

![Example page for the Other category](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-blocks-misc-example.png)

*QR Code / IFrame / Clock Task sit on the lower row. The **red box** marks the QR Code generated from a URL. The three text blocks on the top row now belong to Document.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-blocks-misc-example.png" target="_blank" rel="noopener">View full size</a>

## Block reference

This category has two groups: media / embed blocks for assets, and automation blocks for scheduling and operations. All six blocks are listed below with private options and screenshots; blocks without a private form say where their settings actually live.

### 1. Picture `pic`

**What it does**: Displays an image and doubles as a **trigger**: a click event can turn it into a link or hotspot.

![Picture rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-blocks-misc-example.png)

*This block is not placed individually on the demo page; the image shows the category overview. The actual rendering follows your installation.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-blocks-misc-example.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Asset and events**

| Option | Values / default | Description |
| --- | --- | --- |
| Image source | Picked or pasted inside the block | The drawer has no private form beyond the shared "relate label"; the asset is set inside the block. |
| Click event | Linkage / Jump / Switch page | Click to open a [drawer](./dialog.md) caption or jump to another page. |

### 2. Video `video`

**What it does**: Plays a local video file or a video URL for demos; available options vary by installation and plugins. On first playback or transcode, the host prepares ffmpeg in the background and shows download / extract progress.

![Video rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-blocks-misc-example.png)

*This block is not placed individually on the demo page; the image shows the category overview. The actual rendering follows your installation.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-blocks-misc-example.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Version-dependent options**

| Option | Values / default | Description |
| --- | --- | --- |
| Source URL / file | Set inside the block or in the drawer | Not in the built-in defaults table; follow the panel on your installation. |
| Autoplay / loop / controls | On / Off | Turn autoplay off on demo pages to avoid several videos playing at once. |

### 3. IFrame `iframe`

**What it does**: Embeds an external page by URL; a **custom data config** on the left can fetch data from APIs or web pages.

![IFrame rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-block-iframe.png)

*Rendered example: "No data" placeholder before a URL is set; the target page takes over afterwards.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-block-iframe.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Basic / data**

| Option | Values / default | Description |
| --- | --- | --- |
| URL | Page URL; empty by default | The target must allow embedding; sites sending `X-Frame-Options` render blank. |
| Custom data config | API / web page, GET / POST, request params, output mapping | One of the few native blocks with a Data section; a lightweight data entry point. |
| Cron schedule | Expression or preset; off by default | Like the data-fetch block, it can re-fetch on a schedule. |

### 4. QR Code `qrcode`

**What it does**: Generates a QR code from text or a URL, with render mode, size, colours and a centre icon.

![QR Code rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-block-qrcode.png)

*Rendered example: a black-and-white QR square, optionally with a centre icon.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-block-qrcode.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Basic**

| Option | Values / default | Description |
| --- | --- | --- |
| Value `value` | Text or URL; empty by default | Longer content makes a denser code; prefer short links. |
| Render type `renderType` | Canvas / SVG; default `canvas` | Choose SVG for vector export or high-resolution printing. |
| Centre icon / size | Icon URL or `[icon]name`; empty / `40` | Keep the icon under ~20% of the code to stay scannable. |
| Size `size` | Pixels; default `160` | Increase for projection or print. |
| Foreground / background colour | Default `#000000` / `#ffffff` | Keep enough contrast; light foregrounds are hard to scan. |

### 5. Clock Task `clock`

**What it does**: Fires events on a schedule; at runtime it shows status, a countdown and pause / trigger-now controls.

![Clock Task rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-block-clock.png)

*Rendered example: running state, current time and a countdown to the next trigger.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-block-clock.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Schedule and runtime**

| Option | Values / default | Description |
| --- | --- | --- |
| Trigger time | Cron expression or interval preset | For daily 9am refreshes or scheduled notifications. |
| Status / countdown / pause / trigger now | In-block runtime controls | Verify the schedule without opening the drawer. |
| Linkage action | Output trigger with target blocks | Can trigger [flows](./flow-widget.md), [messages](./dialog.md) or chart refreshes. |

> **Tip**: A clock task is tied to the page and stops when it closes; use a scheduled flow for continuous runs.

### 6. Screen Task `screenTask`

**What it does**: Orchestrates screen, mouse and keyboard actions; it is a workflow card with a fixed node palette.

![Screen Task rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-block-screenTask.png)

*Rendered example: an embedded flow canvas with Start → Input nodes and a node palette.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-block-screenTask.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Style / canvas**

| Option | Values / default | Description |
| --- | --- | --- |
| Flow data `screenFlow` | Node/edge JSON; empty canvas by default | Categories: screen, mouse, keyboard, browser, clipboard, media, system. |
| Flow style `flowStyle` | Edge path, port sizes and colours, card background and shadow | Appearance only; it does not change node logic. |
| Toolbar `toolbar` | Visibility (default `On`), hover or always, position and look | Use hover-to-show on demo pages for a cleaner canvas. |

> **Tip**: See [Flow Widgets](./flow-widget.md): all three workflow cards share running, scheduling and linkage.

## Cheat sheet

| Need | Block | Key options |
| --- | --- | --- |
| Page title / tip bar | [Text](./office.md) | Content, size, alignment, colour, highlight |
| Long guide or template | [Markdown](./office.md) | Content, line height, scroll, link target |
| Styled short paragraph | [Rich Text](./office.md) | Select text → toolbar |
| Clickable diagram | Image | Resource + Event → Linkage / Navigate |
| Embed an external system | IFrame | URL / custom data |
| Share a link | QR Code | Value, size, colours, centre icon |
| Scheduled refresh | Clock Task | Trigger time + linked action |
| UI automation | Screen Task | Flow node wiring |

## Typical setups

1. **Illustrated dashboard** — an IFrame with the help centre beside charts, and a QR Code in the footer for mobile.
2. **Scheduled briefing** — a Clock Task starts a flow at 09:00 → result written to a variable → [Notification](./dialog.md) → [Text](./office.md) block shows the update time.
3. **Interactive diagram** — an Image click opens a [Drawer](./dialog.md) with captions and instructions.

## Notes

- IFrame depends on the target site allowing embedding; `X-Frame-Options` can produce a blank area.
- Longer QR values and smaller sizes are harder to scan — keep values short and the size generous.
- Clock Tasks belong to the page and stop firing when it closes; for continuous scheduling use [Flow Widget](./flow-widget.md) scheduled runs.
- Availability of Image, Video, Code, Terminal and similar blocks can vary with the installed version and plugins — trust your local component panel.
- The first playback or transcode downloads ffmpeg in the background; if that fails, the next use tries again.

## Related

- [Overview](./overview.md) · [Document](./office.md) · [Common Configuration](./common-config.md) · [Windows](./window.md) · [Flow Widgets](./flow-widget.md)
