---
title: IT Interview Bank (fat-it-interview)
sidebar_label: IT Interview Bank
description: "IT Interview Bank (fat-it-interview) v0.1.2: 408 questions across Web Frontend / Java / Backend / Ops / Algorithms / Database / Networking / OS, with cross-category search, practice mode and local progress; 21 algorithm problems animate step by step, every algorithm question ships 7 language samples, JS / TS / React / Vue snippets are runnable, and the dashboard offers six cards (Daily Question, Algorithm Demo, React, Vue, JavaScript, Python)."
---

# IT Interview Bank (fat-it-interview)

> After installing the plugin, an **"IT 面试" (IT Interview)** icon appears in the activity bar. Opening it shows a two-pane workbench: a category tree on the left and a practice page on the right. The current version is **v0.1.2**. The question bank and the algorithm demos both run **entirely in the frontend with no backend**; your practice history and mastery status are stored only in the local browser.

This is a "practice" plugin: it bundles **408 questions** organized into eight tracks — Web Frontend, Java, Backend, Ops, Algorithms, Database, Networking, and OS — each with its own subcategories. Its standout feature is that **21 algorithm problems can be played step by step**: sorting, search, two pointers, linked lists, trees, graphs and DP animate frame by frame instead of just handing you a code snippet.

The newer version adds two practical capabilities: **seven-language code samples** for the algorithm questions (JS / TS / Java / Python / C++ / Go / Rust) and **runnable code blocks** for JS / TS / JSX / TSX / Vue snippets. The dashboard has grown from two cards to six.

## 1. What It Is: A Frontend-Only Practice Plugin

Like FatTools, IT Interview Bank uses the host's plugin contribution points:

- **Activity bar**: an "IT 面试" icon that opens the plugin;
- **Primary sidebar**: only the category tree and search;
- **Workbench page**: an overview and the practice view;
- **Dashboard cards**: six cards in the **IT 面试** category — Daily Question, Algorithm Demo, React, Vue, JavaScript and Python; none needs a data-query config;
- When active, the plugin asks the host to **hide the secondary sidebar and the bottom panel** for more room.

Everything runs in the frontend, so it works offline; practice records live in `localStorage` and are never uploaded. The one exception is the dashboard **Python card**: it calls the host machine's local Python runner instead of downloading an interpreter into the browser.

## 2. Coverage: Eight Tracks, 408 Questions

![IT Interview Bank overview](pathname:///fat-notes-home/img/instruction/fatItInterview/zh/it-home.png)

The opening screen is an **overview** with eight track cards, each showing its question count and a one-line blurb, plus a **mastery progress bar** (mastered x / total). Quick actions at the top: **Daily Question** (a date-stable pick), **Random**, **Continue** (last opened) and **Algorithm Demo (21)**.

:::note About the screenshot
The overview screenshot predates the latest question-bank update, so the counts on the cards are old. Use the **408** in the table below as the current total.
:::

| Track | Count | Subcategories |
| --- | --- | --- |
| Web Frontend | 324 | HTML, CSS, JavaScript, React, Redux, Zustand, Vue, Webpack, Vite, Browser, TypeScript, Performance, Handwritten, Engineering, Web Security, AI Eng, Design |
| Java | 12 | JVM, Collections, Concurrency, Spring, Language basics |
| Backend | 12 | API design, Cache, Message queue, Distributed, System design |
| Ops | 10 | Linux, Docker, Kubernetes, Delivery & Observability, Nginx |
| Algorithms | 21 | Sorting, Search, Pointers & window, Linked list, Tree, Graph, DP |
| Database | 10 | Index, Transaction, SQL, Redis |
| Networking | 11 | TCP, HTTP, HTTPS, DNS, UDP, Sync & transport security |
| OS | 8 | Process & scheduling, Memory, Synchronization, IO & kernel |

Compared with the older release, 44 questions were added: +41 in Web Frontend (39 classic questions plus two runnable new ones) and +3 in Networking. The first- and second-level categories did not change.

> Questions are tagged **Easy / Medium / Hard** (green / gold / red). Each has a prompt (the interviewer's wording), a reference answer (bullet points + code), and follow-ups.

## 3. Sidebar: Category Tree + Cross-Category Search + Progress

![Sidebar: category tree, search box and progress](pathname:///fat-notes-home/img/instruction/fatItInterview/zh/it-sidebar.png)

The primary sidebar holds just two things: a **search box** and the **category tree**.

- The top stat line reads **`408 题 · 已掌握 0`** (408 questions · 0 mastered);
- The tree expands into eight tracks, each with an expand/collapse arrow and a `done/total` mastery count;
- Subcategories also show `done/total`, so you always know how far you've gone.

![Cross-category search: typing "虚拟内存" jumps to the OS / Memory question](pathname:///fat-notes-home/img/instruction/fatItInterview/zh/it-search.png)

The search box searches **across all tracks** by keyword, tag or category (e.g. "虚拟内存"), listing each hit with its **parent / child category path**. The host's **global search (⌘/Ctrl + K)** also reaches interview questions, all tagged "面试题".

## 4. Practice and Practice Mode

![Question page: left list, right prompt and reference answer](pathname:///fat-notes-home/img/instruction/fatItInterview/zh/it-question.png)

Inside any track you get the classic three-pane layout: **question list on the left, detail on the right**.

- The list has keyword search, difficulty filters (All / Easy / Medium / Hard) and an "unmastered only" toggle;
- The detail shows the **difficulty tag, the prompt box**, and three actions: **Mark mastered**, **Add to review**, **Copy answer**;
- The reference answer is **hidden behind a "查看参考答案" button** by default — that's the point of **practice mode**: think first, then check;
- Below the answer sit **follow-ups** that push the topic deeper; the bottom has **Prev / Next** for sequential practice.

Practice mode, mastery and review status are stored locally: mastered questions get a checkmark on cards and lists, and review-flagged ones surface in the overview's **To review** area.

## 5. Seven-Language Samples and Runnable Blocks

All **21 algorithm questions** ship reference implementations in **7 languages**: **JavaScript, TypeScript, Java, Python, C++, Go and Rust**. Tabs above the code block switch languages; a global "code language" selector in the practice page actions applies the choice to **every question at once** and persists it in `localStorage` under `fat-it-interview.codeLang.v1`.

- Java snippets are written inside a class with standard-library imports; C++ follows C++17 with common headers and `using namespace std` preloaded;
- Go and Rust use only the standard library; Monaco now highlights C++ / Go / Rust / Less as well;
- "Copy" on a code block and "Copy answer" both export only the **currently selected language**.

**Runnable blocks** are a separate feature: on a JS / TS / JSX / TSX / Vue code block, click Run (or press `Ctrl + Enter`) to expand an execution block under the answer — code on the left, console on the right. It captures `console.log`, return values and errors. You can **save edits, browse up to 30 local history entries, restore the default and delete the snippet**; unsaved edits trigger a confirmation when you leave. Python snippets in question answers stay read-only, but the **Python dashboard card** below runs code directly.

![JS execution block in an answer: code on the left, console on the right](pathname:///fat-notes-home/img/instruction/fatItInterview/zh/it-execution-block.png)

In the "经典示例-函数工厂" screenshot, running the snippet prints `开始运行 JavaScript`, `Hello,Alicia ha`, `Hey,Bobha ha` and `运行完成` to the console: the closures `sayHello` / `sayHey` keep their own `greeting`, so what the answer claims is exactly what actually runs.

The sidebar **Settings** menu also has an "execution block" group where you can choose the display type (code / runnable), style (light / dark) and console placement (bottom / right). These preferences stay on this device too.

## 6. Algorithm Demos (the Highlight): Watch Algorithms Run Step by Step

This is the feature most worth calling out. **21 algorithm problems don't just give an answer — they animate**:

Bubble, selection, insertion, quicksort, merge, heapsort, binary search & lower bound, two pointers, sliding window, move zeroes, BFS, DFS, reverse linked list, cycle detection, 0/1 knapsack, climb stairs, max subarray, LCS, inorder & level-order traversal.

Each ships an **algorithm player** with:

- a **visualization stage** in one of six forms — bars, array (with pointers), grid (graph search), linked list (SVG nodes + pointers), matrix (DP table), tree (traversal);
- **step controls**: `Prev / Play / Next / Reset`, frame by frame or auto-play;
- **speed**: `0.5x / 1x / 2x / 4x`;
- a **progress slider** to jump to any step;
- a **legend** coloring "compare / swap / pivot / done / focus" so each step is readable;
- **editable input**: most demos let you supply your own data (e.g. `5,1,4,2,8`) and hit "重新演示" (Replay) from your input.

![Algorithm demo: bubble sort bars with the player controls](pathname:///fat-notes-home/img/instruction/fatItInterview/zh/it-algo-bubble.png)

Take **bubble sort**: bar height is the value, each step highlights the pair being "compared" or "swapped", and after a pass the max is colored "done" (green); the legend tells you each bar's state at a glance, and the speed/slider are always adjustable.

![Algorithm demo: reverse linked list, prev / curr / next pointers advancing per step](pathname:///fat-notes-home/img/instruction/fatItInterview/zh/it-algo-list.png)

Now **reverse linked list**: nodes are rounded value boxes, arcs show pointer direction, and `prev / curr / next` are color-coded by position. Stepping through makes the "remember next, point curr.next to prev, advance all three" sequence obvious, instead of mentally simulating Java/JS code.

The other visualizations read similarly: binary search & lower bound use an **array with lo/hi/mid pointers**, sliding window an **array with a window highlight**, BFS/DFS a **grid (frontier / visited / path)**, 0/1 knapsack and LCS a **matrix (DP table)**, inorder/level-order a **tree (stack / queue / visiting / visited)**. On the same page you get **prose + code + seven-language samples** and the **playable demo**, so theory and practice line up.

## 7. Dashboard Cards: Six Ways to Bring Questions and Code to Your Workbench

![The IT 面试 group in the add-component panel: Daily Question, Algorithm Demo, React, Vue, JavaScript, Python](pathname:///fat-notes-home/img/instruction/fatItInterview/zh/it-block-cards.png)

The plugin registers an **IT 面试** category in the add-component panel with six cards. None uses data-query configuration; code lives in each card's own options and is saved with the canvas.

| Card | Type id | Default size (w×h) | What it does |
| --- | --- | --- | --- |
| Daily Question | `fat-it-interview.daily` | 4×12 | Shows today's pick; peek at the answer in-card or "在题库中打开" to jump to the practice page |
| Algorithm Demo | `fat-it-interview.algo` | 6×16 | Pick any of the 21 demos from a dropdown and play it on the dashboard |
| React | `fat-it-interview.react` | 18×48 | Code / console / preview panes for React components |
| Vue | `fat-it-interview.vue` | 18×48 | Code / console / preview panes for Vue 3 single-file components |
| JavaScript | `fat-it-interview.javascript` | 16×48 | Code / console panes for JS / TS snippets |
| Python | `fat-it-interview.python` | 16×48 | Code / console panes backed by the local Python runner |

All four code cards execute only when you click Run or press `Ctrl + Enter`. `console` output (including errors) goes to the console, and theme and console placement (bottom / right) can be changed in the display config.

- **React**: write `function App()` or `export default` a component; it renders in a sandboxed iframe. React 18 is bundled, with JSX, Hooks and TypeScript types; `lodash` and `antd` can be imported. Less must be enabled in the config and `@import` / `@plugin` are blocked.
- **Vue**: write a Vue 3 single-file component (`<script setup>`, `<template>`, `<style>`) or `export default` a component. Vue 3 and ant-design-vue are bundled (`antd` maps to the same component set), and `<style scoped>` / `lang="less"` are compiled. JSX is not compiled.
- **JavaScript**: `lodash` / `lodash-es` are available and the `return` value is printed to the console; each run times out after 15 seconds.
- **Python**: runs through the host's local runner. Allowed imports are `collections`, `json`, `math`, `re`, `datetime`, `time`, `itertools` and `functools`; `print` and the `return` value both appear in the console, with the same 15-second timeout.

React / Vue / JS cards run in a same-origin-free sandbox iframe and cannot read host pages or local storage; the Python card runs in the host machine's Python environment — do not run untrusted code.

## 8. Commands and Settings

- Command **`fat-it-interview.openQuestion`**: open a question by id (e.g. from a script or shortcut);
- Command **`fat-it-interview.ping`**: returns `pong` and the current question count (408), for a quick health check;
- **Settings page**: explains the built-in count, that practice mode hides answers by default, that mastery/review stay local, how `openQuestion` works, and the **execution block display type / theme / console placement** described above.

## 9. Summary

IT Interview Bank combines "memorizing", "watching algorithms run" and "running code yourself":

- **408 questions across eight tracks**, cleanly categorized, cross-searchable, with difficulty and mastery progress;
- **Practice mode** quizzes you before revealing answers; mastery and review live on the device;
- **21 algorithm problems animate step by step** — six visualizations plus step/play/speed/editable input — and include seven-language samples;
- **Runnable code blocks** let you verify JS / TS / React / Vue snippets right on the question page;
- **Six dashboard cards** (Daily Question, Algorithm Demo, React, Vue, JavaScript, Python) embed practice and code experiments into your everyday workbench.

Great for daily review, pre-interview cramming, and actually *seeing* algorithms rather than memorizing them.
