---
sidebar_position: 8
title: Document
sidebar_label: Document
description: "FatNotes Document components: Text, Markdown, Rich Text, plus Excel, Word, PPT and PDF — content sources, file formats and inline reading."
---

# Document

> Document blocks are for **writing on a page and reading originals**. The three text blocks cover titles, notes and fine typography; Excel / Word / PPT / PDF embed existing office files. All of them can sit next to a dashboard so readers can check the source material without leaving the page.

## Category at a glance

| Block | Purpose | Typical use |
| --- | --- | --- |
| **Text** | Plain text + style options | Banner, tip bar, short label |
| **Markdown** | Structured content in Markdown | Guides, templates, notes |
| **Rich Text** | WYSIWYG fine typography | Summaries, profiles, coloured highlights |
| **Excel** | `xlsx` / `csv` (JSON for local storage), dark mode | Expense details, raw ledger |
| **Word** | `docx` preview | Policies, meeting material |
| **PPT** | `pptx` presentation with paging | Reports, proposals |
| **PDF** | PDF reader | Reports, contracts, archives |

![Example page for office-file blocks in the Document category](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-blocks-office-example.png)

*A real expense spreadsheet on the left. The **red box** marks the Excel block, which keeps its toolbar, sheets and editable cells.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-blocks-office-example.png" target="_blank" rel="noopener">View full size</a>

## Choosing a text block

| | Text `text` | Markdown `markdown` | Rich Text `richText` |
| --- | --- | --- | --- |
| Editing | Plain text + style options | Markdown syntax | WYSIWYG toolbar |
| Length | One to a few lines | Medium / long, structured | Short, finely styled |
| Typography | Font size, bold / italic, colour, horizontal & vertical alignment, wrapping, highlighted words | Headings, lists, tables, quotes, code blocks, links | Bold, italic, underline, inline code, text colour, headings, quotes, lists |
| Use | Banners, tips, labels | Guides, templates, notes | Summaries, profiles, coloured highlights |

**Options**: Text — content, font size, bold/italic, colour, alignment, auto wrap, text highlights. Markdown — content, font size and colour, line height, scroll, open links in a new tab. Rich Text — a Slate node array; select text to open the style toolbar (strikethrough is not supported).

:::tip A reliable page header
Start a page with a **Text banner** (chapter name + one-line purpose), a **Markdown card** (key points and steps), then several [Charts](./chart.md), and finish with a **Text tip bar**. Every example page in this documentation set follows that layout.
:::

## Two content sources for office files

Excel / Word / PPT / PDF share the same question: **where does the content come from?**

| Storage type | Meaning | Best for |
| --- | --- | --- |
| **File storage** | Pick or drag a local file; the block records its path | Existing reports, official documents, originals to keep |
| **Local storage** | Store content as JSON / text inside the page | Lightweight tables, self-contained examples |

:::note An empty block is normal
A newly added Excel / Word / PPT / PDF block shows a blank placeholder or "No data" until a file is selected. That means **no file chosen yet**, not a broken component.
:::

![Private options of an Excel block](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-blocks-office-config.png)

*Right side of the drawer: title, file path and the "Select file" button in **Basic**, plus a dark-mode switch for Excel.*

## Block reference

All seven blocks are listed below with private options and screenshots. Text-block appearance still comes from [Common Configuration](./common-config.md); office-file private options sit mainly in the right-hand **Basic** group.

### 1. Text `text`

**What it does**: Plain text plus style options; ideal for banners, hint bars and short captions.

![Text rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-block-text.png)

*Rendered example: one bold dark line, centred horizontally and vertically.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-block-text.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Style**

| Option | Values / default | Description |
| --- | --- | --- |
| Content `content` | Plain text; empty by default | Short content only; use Markdown for long text. |
| Font size / bold / italic / colour | Auto / `Off` / `Off` / `#172634` | Basic typography; banners usually use a large bold size. |
| Horizontal / vertical alignment | Default `Centre` / `Centre` | Positions the text inside the card; hint bars are usually left-aligned. |
| Auto wrap / background colour | Default `On` / inherited frame background | Wraps long lines; the background colour can make a hint bar. |
| Highlight `textHighLight` | Keyword + colour rules; empty by default | Colours chosen words, e.g. "Warning" in red. |

### 2. Markdown `markdown`

**What it does**: Renders structured long-form Markdown: headings, lists, tables, quotes, code blocks and links.

![Markdown rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-block-markdown.png)

*Rendered example: a Markdown card showing a heading, bold text and a list.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-block-markdown.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Style**

| Option | Values / default | Description |
| --- | --- | --- |
| Content `content` | Markdown text; empty by default | Standard syntax; the demo pages use it for all note cards. |
| Font size / bold / italic / colour | Auto / `Off` / `Off` / `#172634` | Card-wide typography; use Markdown syntax for local emphasis. |
| Line height `lineHeight` | Number; default `1.6` | 1.6–1.8 is comfortable for long text. |
| Scroll `scroll` | On / Off; default `On` | Keeps overflow inside the block instead of stretching the canvas. |
| Open links in new tab | On / Off; default `On` | Keeps the dashboard open when a reference link is clicked. |

### 3. Rich Text `richText`

**What it does**: WYSIWYG formatting: select text and use the toolbar for bold, italic, underline, inline code and colour.

![Rich Text rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-block-richText.png)

*Rendered example: one paragraph mixing bold, coloured and underlined spans.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-block-richText.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Content and toolbar**

| Option | Values / default | Description |
| --- | --- | --- |
| Content `richText.content` | Slate node array; one sample paragraph by default | Generated by the editor; editing the JSON by hand is not recommended. |
| Supported styles | Bold / italic / underline / inline code / colour / heading / quote / list | Unsupported styles such as strikethrough are ignored. |

### 4. Excel `excel`

**What it does**: Embeds a viewable / editable spreadsheet with its toolbar, formulas, sheet tabs and zoom controls.

![Excel rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-block-excel.png)

*Rendered example: a real Q3 marketing expense sheet with ribbon, worksheet tabs and grid cells.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-block-excel.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Basic**

| Option | Values / default | Description |
| --- | --- | --- |
| Storage `storageType` | File / Local; default `File` | File stores a path (device dependent); Local embeds the content in the page. |
| File type `fileType` | `xlsx` / `csv` / JSON; default `xlsx` | Re-pick the file after switching formats. |
| File path `filePath` / select file | Empty by default; pick or drag an Excel / CSV / JSON file | An empty path shows a placeholder — normal, not a broken block. |
| Dark mode `darkMode` | On / Off; default `Off` | Affects the inner sheet only, not the card frame. |
| Content `content` | JSON string for Local storage | Paste JSON for a small table without an external file. |

> **Tip**: To chart data from Excel, register it under Data → Data Source first, then query it with a [chart](./chart.md); this block only displays the original.

### 5. Word `word`

**What it does**: Embeds a Word document preview for policies, notes or meeting minutes next to your data.

![Word rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-block-word.png)

*Rendered example: a Word preview with Home / Insert ribbon, body text and 100% zoom.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-block-word.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Basic**

| Option | Values / default | Description |
| --- | --- | --- |
| Storage / file type | File / Local; default `File` + `docx` | Legacy `.doc` is not supported. |
| File path / select / drag | Empty by default | The document appears as soon as a `.docx` is chosen. |
| Dark mode / content | On / Off; text for Local storage | Same as Excel. |

### 6. PPT `ppt`

**What it does**: Embeds and plays a presentation with previous / next controls and a page counter.

![PPT rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-block-ppt.png)

*Rendered example: an editable FatPPT canvas with a "1 / n" page indicator.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-block-ppt.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Basic**

| Option | Values / default | Description |
| --- | --- | --- |
| Storage / file type | Default `File` + `md` (FatPPT text) | `.pptx` is supported; legacy binary `.ppt` is not. |
| File path / select file | Empty by default | Moving or deleting the file makes the block blank again. |
| Dark mode / content | Default `Off` / empty | Dark mode applies to the slide canvas only. |
| Paging (runtime) | Previous / Next / page N of M | Operated inside the block, not in the drawer. |

### 7. PDF `pdf`

**What it does**: An embedded PDF reader for reports, contracts and archives; the smallest option set.

![PDF rendered example](pathname:///fat-notes-home/img/instruction/sysBlocks/en/sys-block-pdf.png)

*Rendered example: "No data" placeholder before a file is chosen; the reader takes over afterwards.* · <a href="/fat-notes-home/img/instruction/sysBlocks/en/sys-block-pdf.png" target="_blank" rel="noopener">View full image</a>

**Private configuration**:

**Basic**

| Option | Values / default | Description |
| --- | --- | --- |
| File path / select file | Empty by default | Pick or drag a `.pdf`; a stale path leaves the block empty. |
| Content `content` | Content for Local storage; empty by default | PDF has no file-type or dark-mode switches. |

## Office-file blocks vs. Data Source

| | Excel / Word / PPT / PDF | Data Source / Data Processing |
| --- | --- | --- |
| Goal | **Humans read** the original document | **Machines compute** from it |
| Part of queries | No | Yes |
| Can drive charts | No | Yes |
| Output | Spreadsheet / document view | Tables, fields, metrics |

> To chart data from an Excel file, register the table under *Data → Data Source* and query it with a [Chart](./chart.md). The Excel block only displays the original.

## Typical setups

1. **Document page** — Text banner + Markdown guide + Rich Text summary, split with a [Block Panel](./layout.md).
2. **Data + evidence** — dashboard on top, Excel with raw details below.
3. **Report page** — a centred PPT with Markdown talking points beside it and the full PDF underneath.
4. **Policy board** — a flow page with the Word policy document alongside.
5. **Project space** — [Tabs](./layout.md) splitting Excel / Word / PPT / PDF into four pages.

## Notes

- Rich Text supports only the styles offered by its toolbar; unsupported styles such as strikethrough are ignored.
- Excel / Word / PPT / PDF blocks have no query panel; the drawer shows no data section.
- File storage depends on path availability — prefer local storage or a shared location for cross-device pages.
- Large files slow down page load; combine with tab "destroy on hide" or a collapsible [Group](./layout.md).
- Dark mode affects the inner viewer only, not the card's [common configuration](./common-config.md).

## Related

- [Overview](./overview.md) · [Common Configuration](./common-config.md) · [Charts](./chart.md) · [Layout](./layout.md) · [Others](./misc.md)
