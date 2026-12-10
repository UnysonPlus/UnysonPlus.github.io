---
sidebar_position: 11.8
title: Kinetic Scene
slug: /studio-scene
description: Play a timeline motion-graphics scene made in Unyson+ Kinetic Scenes inside any Unyson+ page, as live HTML, and edit it in the Studio straight from the element.
---

# Kinetic Scene

Put a scene made in the [Kinetic Scenes](/kinetic-scenes) on any page: kinetic type, shapes and images animated on a
timeline, playing as **live HTML**. The words stay real text (sharp at any size, readable by search engines and screen
readers), the whole scene weighs a few kilobytes, and it has its own layout for desktop, tablet and mobile.

[See the live demo](https://demos.unysonplus.com/animation-engine/studio-scene/) on the demos site.

## Add it

Builder palette → **Animation Engine** → **Kinetic Scene**. Then either:

- **Paste a scene.** In the Studio, use **Export → Embed code** (or **Save** for the scene file) and paste it into the
  element's **Scene** field. Both work; the element reads the scene out of the embed code.
- **Open it in the Studio.** Click **Open in Kinetic Scenes**. The Studio opens in a new window with this element's
  scene loaded (or your current Studio work, if the element is empty). Edit it, then click **Save to page** in the Studio's
  green bar: the scene comes straight back into the field. Update the page to keep it.

Under the field, a summary shows what is pasted ("Make it move": 7 layers, 7 s), or what is wrong with it.

## Layout tab

Each option starts at **Scene default**, which keeps what was set in the Studio.

| Option | What it does |
|---|---|
| **Height** | How tall the scene may grow: **keep the shape** (the page scrolls if it is taller than the window), **keep the shape, never taller than the window**, or **fill the window**. |
| **Header height** | Pixels left for a sticky site header when the scene is capped to, or fills, the window. A scene that plays as the page scrolls is held in place just below this height. |
| **Starts** | When the scene plays: when scrolled into view, when the page loads, or **as the page scrolls** (the scroll position plays it forwards and back, with the stage held in place while it plays). |
| **Scroll length** | For a scene that plays as the page scrolls: how many screens of scrolling it takes while held in place. 0 keeps the scene's own setting. |
| **Loop** | Loop or play once. |
| **Pictures and videos load** | **When the scene comes near the screen** (the default) or **With the page**. See [Loading only what is seen](#loading-only-what-is-seen). |

### Loading only what is seen

A scene's pictures and video clips can weigh several megabytes. By default they download only when a visitor scrolls
within about one screen of the scene, so a scene further down a page costs nothing for visitors who never reach it.

- The scene keeps its size, its layout and its words from the start: only the files wait, so nothing on the page moves
  when they arrive.
- A scene at the top of the page, or less than a screen below it, loads its files as the page opens, just as before.
- **Then part by part** (since Animation Engine 1.5.38): when the scene comes near, only the files of the parts that
  play in its first ten seconds download. Each later part's files follow as the scene gets within ten seconds of it,
  so a visitor who watches the opening of a long explainer and moves on never downloads the rest. Jumping ahead (a
  scroll-driven scene scrolled quickly) fetches that part at once. Choosing **With the page** loads everything at once.
- Sound already waits for the visitor to turn it on.
- Still loaded with the page: pictures used to fill a shape, Lottie animations and 3D models.

Choose **With the page** when the scene must be ready the instant it is reached, for example a scene that plays as the
page scrolls and starts right below a short section. Embed code copied from the Studio behaves the same way; add
`data-upw-load="page"` to its `<div data-upw-scene>` to load the files with the page.

### Starting only what is seen

A scene is also a program: before it can play, the player has to build its layers, split its words into letters and
prepare every animation. For a long scene that is seconds of work on a phone, and it used to happen for every scene on
the page the moment the page opened. Since Animation Engine 1.5.68 (player 0.0.90) the work is spread out:

- **Its place is kept from the first paint.** The page's HTML already holds an empty box of the scene's size (its
  height setting, its shape on desktop and on phones, and the space left for a sticky header), so the sections below a
  scene no longer jump down when the player starts.
- **A scene starts when it comes near the screen**, about one screen away. Scenes further down the page do nothing
  until a visitor scrolls towards them, and a scene that is hidden (for example a block hidden on phones) never starts
  on that device.
- **A long scene builds one part at a time.** The parts are its top-level groups, usually its acts. Only the part on
  screen and the next one are built; the rest follow as the playhead reaches them, a couple of seconds ahead. A scene
  of nineteen acts opens as fast as its first act. Jumping to a later moment builds that part at once.

What still starts with the page: a scene that **plays as the page scrolls** (its height is part of the page's
scrolling), a scene set to **play when the page loads**, and any scene whose media loading is **With the page**.

Nothing changes in how a scene looks or plays, and there is nothing to switch on. On the page this was measured on (a
home page with seven scenes, one of them four minutes long, on a simulated mid-range phone), the time the page was
frozen while loading fell from about 8.7 seconds to about 3.5, and the layout shift score (CLS) from 0.83 to 0.

Limits: the kept place uses the window's width to choose between the desktop and phone shape, so a scene in a narrow
column on a wide screen is corrected when the player starts (before it is scrolled to, in most layouts). A scene whose
layouts are chosen by the window's shape rather than its width, and a scroll-driven scene, get no kept place.

**Custom code clips** in a scene run only when the page's author is allowed to publish unfiltered HTML (administrators
and editors on a single site), the same rule as Motion Snippet. For any other author they are skipped and the rest of the
scene plays.

Visitors who have turned off animation in their system settings always see the scene's still frame instead.

## Search tab

An animation shows its words a few at a time, scrambled, masked or mid-effect, so a search engine looking at the moving
scene would read fragments. The element therefore also writes the scene's words into the page once, as plain text, in
the order they appear: the headline as a heading, each act's headline one level below, the rest as paragraphs. Search
engines index that text and screen readers read it; visitors see the animation, which screen readers skip so nothing is
read twice.

| Option | What it does |
|---|---|
| **Headline as** | The heading level the scene's headline gets: Heading 1 (only when the scene is the page's main title; a page has one), Heading 2 (the default, a section) or Heading 3, or a plain paragraph. |
| **Text for search engines** | Include the scene's words, or mark the scene **decorative**: no text at all, and hidden from screen readers. Use that for animation that only decorates. |

**Scene default** uses what the scene says (set in the Studio under **Search engines and screen readers**, where you
also see exactly what gets written).

## Good to know

- **Layouts follow the element's width, not the screen's.** In a half-width column, a scene uses the layout that fits
  that width (often its mobile one).
- **Nothing loads from outside your site.** The scene player ships with the plugin and loads only on pages that use the
  element. Web fonts named in the scene still load from their font service.
- **It plays alongside the rest of the Animation Engine**, including Scroll Motion, without interfering.
- **Scenes made in the Studio are versioned.** If the Studio's scene format changes, the element's player is updated with
  the plugin, and older scenes keep playing.
