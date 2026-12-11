---
sidebar_position: 11.32
title: Hover Image List
slug: /hover-image-list
description: A hover image preview for WordPress. Point at a name in a list and its picture slides in beside the pointer; on a phone each picture sits beside its name. Use your own list, your posts or a menu.
---

# Hover Image List

**Hover Image List** is a list of big names. Pointing at one brings its picture in, beside the pointer or at the right of the list, and the picture changes as the pointer moves down the list. It suits a portfolio, services, a team, places or a menu.

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/hover-image-list/)**.

## Where to find it

Builder palette → **Animation Engine** → **Hover Image List**. It needs the Animation Engine extension, version 1.5.79 or later.

## List tab

**The names come from:**

| Source | What it shows |
| --- | --- |
| **A list you type** | Your own names. Each has a **Name**, a **Small text** at the right end (optional), a **Picture**, a **Link** (optional) and **Open in a new tab**. |
| **Posts** | The newest posts, pages or other content: the title, the featured image and a link. Choose **how many** (2–20) and the small text: category, year, date or none. |
| **A menu** | The top-level items of one of your menus. Each shows the featured image of the page it links to. |

| Option | Default | What it does |
| --- | --- | --- |
| **Each name is a** | Heading 3 | Heading 2–4 or a paragraph. |
| **Number them** | No | 01, 02, 03 in front of the names. |

<img src="/img/animation-engine/hover-image-list/list.png" alt="The List tab of the Hover Image List element" width="825" />

## Picture tab

| Option | Default | What it does |
| --- | --- | --- |
| **How pictures change** | Slide | **Slide** (like a reel), **Fade**, **Wipe** or **Zoom**. |
| **Where** | It follows the pointer | Beside the pointer, or **at the right of the list**. |
| **Lean as it moves (°)** | 8 | 0–25. How much the picture leans as it follows. |
| **Follow speed** | 0.5 | 0.1–1. Lower lags behind the pointer more. |
| **Picture width (px)** | 300 | 140–560. |
| **Shape** | Portrait | Portrait, square or landscape. |
| **Rounded corners (px)** | 8 | 0–60. |
| **On phones and tablets** | Each picture beside its name | Or show the names only. |

<img src="/img/animation-engine/hover-image-list/picture.png" alt="The Picture tab of the Hover Image List element" width="825" />

## Style tab

| Option | Default | What it does |
| --- | --- | --- |
| **Name size (px)** | 48 | 18–120. It gets smaller by itself on narrow screens. |
| **Space above and below (px)** | 22 | 4–70. |
| **Lines between them** | Yes | A thin line between the names. |
| **Dim the others** | Yes | The other names fade back while one is pointed at. |
| **Move the name a little** | Yes | The name pointed at steps to the right. |
| **Colors** | The page's own | The names, the name pointed at, and the small text. |

<img src="/img/animation-engine/hover-image-list/style.png" alt="The Style tab of the Hover Image List element" width="825" />

## Phones, speed and accessibility

- **On phones and tablets**, where there is no mouse, each picture is shown beside its name. The same happens if JavaScript is off, and on a screen narrower than 768 px.
- **Keyboard:** moving through the links with the Tab key shows the pictures too. (Names without a link can't be reached with Tab.)
- **Reduced motion:** the pictures change at once, without sliding or leaning.
- The pictures load when the list comes near the screen.

## Good to know

- A name without a picture simply shows none.
- With **at the right of the list**, the list makes room for the picture, so nothing is covered.
- To leave pictures behind the pointer instead, use the [Image Trail](/animation-engine/image-trail).
