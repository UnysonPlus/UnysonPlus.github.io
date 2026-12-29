---
sidebar_position: 12.99985
title: Code Tabs
slug: /code-tabs
description: A code window with a tab per language, where the code types itself when it comes into view or when a tab is picked. Light syntax colours, a copy button and an optional cycle through the tabs, for SDK, API and install pages.
---

# Code Tabs

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Code Tabs in the **Animation Engine**
group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A code window for software and developer pages. Each tab holds the same example in another language (JavaScript,
Python, Go…) or one step of a set-up (Install, Config, Deploy). When the window comes into view, the code types itself
out with a blinking caret; picking another tab types that one. Keywords, text in quotes, comments and numbers get their
own colours, a **Copy** button copies the open tab, and the window can move through the tabs by itself until a visitor
picks one.

The code is written into the page as text, so it reads without JavaScript, search engines see all of it, and screen
readers hear the whole code at once instead of the typing.

*Needs Animation Engine 1.6.24 or later.*

**See it live:** the [Code Tabs demo page](https://demos.unysonplus.com/animation-engine/code-tabs/) shows a
dark window that types and cycles beside a pitch, three numbered steps with line numbers, a single YAML file with
no window dots, and a window in your own accent colour.

<img src="/img/animation-engine/code-tabs/examples.webp" alt="Two code windows. Top: a dark window with three grey dots, the tabs JavaScript, Python and Go with Python chosen, the file name checkout.py and a Copy button; the Python code shows from your_sdk import flags, a grey comment, an if line with the text new-checkout in green, and a blue render_checkout call with the number 2 in amber. Bottom: a light window with line numbers and the tabs Install, Config, Deploy, HTML, CSS and SQL, Config chosen, showing a JSON file with blue keys, green text, an amber number and false in the accent colour." width="1100" />

## Add it

Builder palette → **Animation Engine** → **Code Tabs**.

1. In **Code**, edit the three example tabs or add your own: a **Tab name**, the **Language**, an optional **File name**
   and the **Code**.
2. Choose how it types (**Typing**) and how fast.
3. In **Look**, pick the dark or light theme and the window style.

It takes the full width it is given, so it works across a section or in one column of a two-column hero.

## Tabs

Each tab has:

| Field | What it does |
| --- | --- |
| **Tab name** | The tab's label. Blank uses the language name. |
| **Language** | Sets the colours: JavaScript, TypeScript, Python, Go, Ruby, PHP, Java, C#, Rust, Swift, Kotlin, Shell / terminal, JSON, YAML, HTML, CSS, SQL, or plain text with no colours. |
| **File name** | Shown at the right of the title bar while the tab is open, e.g. `checkout.js`. |
| **Code** | Shown exactly as written, indents included. Tabs in the code become four spaces. It is only text: it is never run. |

With one tab there is no tab row: the title bar shows the tab's name (or its file name). A tab with no code is skipped.

The colours are a light touch, not a full code editor: keywords take the accent colour, text in quotes is green,
comments are grey and slanted, numbers are amber, and function calls are blue. In **Shell / terminal**, a `$` prompt is
grey, the command after it is blue and the `--flags` are pink. In JSON and YAML the keys are blue; in HTML the tags take
the accent colour and the attribute names are blue; in CSS the property names are blue.

## How it types

| Typing | What happens |
| --- | --- |
| **Type when it comes into view, and again when a tab is picked** (the default) | The first tab types out once a third of the window is on screen. Each tab a visitor picks types out again. |
| **Show the first tab at once; type when a tab is picked** | The first tab is there from the start; only the tabs a visitor picks type. |
| **Never type** | Every tab shows its code at once. |

**Typing speed** is in characters a second (20 to 400; 90 is a calm typist). The window is always as tall as its
longest tab, so nothing on the page moves while the code types or the tabs change.

**Cycle through the tabs** moves to the next tab by itself once a tab is typed and has been shown for **Hold each
tab** seconds, and starts again after the last one. It rests while the pointer is over the window or while the window
has keyboard focus, pauses while it is off screen, and stops for good once a visitor picks a tab.

## Copy

The **Copy** button copies the open tab's code, exactly as written, and says **Copied** (change the word in **Copied
message**) for a moment. Screen readers hear the same word.

## Keyboard and screen readers

The tab row is a standard tab list: **Tab** reaches the open tab, the **left** and **right arrow** keys move between
tabs and open them, **Home** and **End** go to the first and last. Screen readers hear the whole code of the open tab at
once (the typing is for the eye only), and the tab row is named "Language" unless you give it another name in **Name for
screen readers** (e.g. "Code examples").

## Less motion, no JavaScript and phones

- With **reduce motion** on (and the Animation Engine's "respect reduced motion" setting on), the code shows at once and
  the tabs never cycle by themselves.
- Without JavaScript, and in the page builder and the Live Editor, the first tab shows in plain colours.
- On phones the file name and the word **Copy** are hidden (the copy icon stays), the code is 1 px smaller, the tab row
  scrolls sideways when the tabs do not fit, and long lines scroll sideways inside the window, following the caret as it
  types.

## Options

### Code

| Option | What it does |
| --- | --- |
| **Tabs** | The tabs (above). |
| **Typing** | When it types (above). |
| **Typing speed** | Characters a second, 20 to 400. |
| **Cycle through the tabs** | Moves through the tabs by itself (above). Off by default. |
| **Hold each tab** | With the cycle: seconds a typed tab stays, 1 to 12. |
| **Copy button** | On by default. |
| **Copied message** | The word shown after copying. |
| **Name for screen readers** | Names the tab row. Blank = "Language". |

### Look

| Option | What it does |
| --- | --- |
| **Theme** | **Dark** (near-black) or **Light** (near-white with a hairline border). |
| **Window** | **Title bar with three dots**, **Title bar without dots**, or **No title bar** (the tabs sit straight on top of the code, and no file name shows; with a single tab there is no bar at all: just the code, with the copy button in its top-right corner, 1.0.1 or later). |
| **Line numbers** | Numbers in the left margin. Off by default. |
| **Blinking caret** | Keeps the caret blinking at the end once the code is typed. Off: it shows only while typing. |
| **Code size** | 11 to 22 px (phones use 1 px less). |
| **Corner rounding** | 0 to 32 px. |
| **Least height in lines** | The window is as tall as its longest tab, and at least this many lines. |
| **Most height** | Longer code scrolls inside the window. 0 = no limit. |
| **Background**, **Code colour** | Empty = the theme's own. |
| **Accent** | The open tab's underline, the caret and the keywords. Empty = the site's accent colour. |
| **Shadow** | A soft shadow under the window. On by default. |

## Good to know

- Keep each tab short: 4 to 15 lines read best. Long code is better as a plain [Code Block](/shortcodes/content-elements/code-block) or a link to the docs.
- Write the same task in each language tab, so a visitor can compare them.
- The colours come from the site's accent colour; on a light page a dark window stands out, on a dark page a light one does.
