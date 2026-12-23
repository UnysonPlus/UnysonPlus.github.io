---
sidebar_position: 9.95
title: A video from a website, for AI agents
description: Give an AI agent a website address and it starts a Kinetic Scenes video from the site itself - its real words, colours, fonts and pictures - opening on the real page in a browser window, then the headline, the page further down and the call to action.
keywords: [website to video, video from a website, url to video, ai agent video, claude code video, product video from a website, website promo video, kinetic scenes]
---

# A video from a website, for AI agents

Give an AI agent a website address, and it can start a video from the site itself. The AI Dev Kit opens the site,
saves its real words, colours, fonts and pictures, and builds a starter scene from them. The agent then makes it yours:
your angle, a voice-over, music, more beats. It is the same start as **A website** on the
[start screen](./start-screen.md), which works only from the Studio's own AI assist, now open to Claude Code, Codex,
Cursor and any other agent that uses the kit.

<img src="/img/kinetic-scenes/website-video.png" alt="Four frames of a starter scene made from a website: the page in a browser window with its address, opening on its header; the site's headline in its own font and colours; the page again further down; and the closing frame with the site's name, its call to action and its address." width="825" />

## How to ask for it

With the AI Dev Kit running, ask your agent in your own words:

> Make a 30-second vertical video from https://your-site.com for Instagram Reels.

The agent calls the kit's `scene_from_website` tool (or runs `from-website` on the command line), looks at the page,
builds on the starter scene, and gives you a link to preview it in the Studio. It does not render the video until you
ask: you can also export it yourself with **Export › Video**.

## What it reads from the site

Everything goes into one folder, so you and the agent can see exactly what the video is made from:

| File | What is in it |
|---|---|
| `site.json` | The page's title, description and name, its headline, up to eight section headings, a few paragraphs, its buttons and the **call to action** (the first button after the headline, not one in the menu), its colours (the page, the words, the hero behind the headline, the main button), its fonts and its logo's address. |
| `page.jpg` | The whole page as one picture, 1440 pixels wide. |
| `phone.jpg` | The whole page as a phone shows it. |
| `top.jpg`, `next.jpg` | The first two screens. |

The long pictures are taken one screen at a time and joined, so sections sized to the screen and scroll animations
come out as visitors see them. The page is first scrolled to the bottom and back so late pictures load, then reloaded
so an animated hero starts from its first state.

## What the starter scene shows

Every word in it comes from the page. Nothing is invented.

1. **The real page in a browser window**, with a plain bar and the site's address in it, large enough to read on a
   phone. It opens on the site's header, holds it for a moment, then scrolls down at a natural speed (about 620 pixels
   a second on a 1920 pixel wide video). Landscape and square videos show the desktop page; vertical (9:16) and 4:5
   videos show the phone page.
2. **The headline** in the site's own font and colours, with its description under it.
3. **The page again, further down**, so the picture changes between the words.
4. **The site's own section names**, when it has enough of them.
5. **The close**: the site's name, its call to action and its address.

It is an ordinary scene: every layer can be changed in the Studio, and the browser window is a set of plain layers
(the page, the bar, its buttons, the address) lined up together.

## What the agent adds

- **Your angle**: what the video is for and who it speaks to.
- **A voice-over and music**, and more beats from the site's own words.
- **The rules for showing a website**: the header first, the address bar on screen while the page scrolls, a lively
  scroll, and captions over the page that look like film subtitles rather than part of the site.

The agent is told never to add claims, prices, numbers or names the site does not say.

## Options

| Option | What it does |
|---|---|
| `url` | The website address (`https://…`). |
| `format` | `16x9` (the default: YouTube and websites), `1x1`, `4x5` or `9x16` (Reels, Shorts, TikTok). |
| `out` | The folder for the files (by default `website-<address>` where the kit runs). |
| `scene` | `false` reads the site without building a scene. |

On the command line:

```
node studio-cli.mjs from-website https://your-site.com --format 9x16 --out my-site-video
```

Reading a site takes about a minute: the page is opened twice, on a desktop and on a phone, and each screen is given
time to load. No AI runs inside this step, so it costs nothing; the agent's own work afterwards uses its own plan.

## Limits

- The site is read as a new visitor sees it: pages behind a sign-in, a cookie wall that covers the page or a bot check
  come out that way.
- A very long page is cut after about 7,200 pixels (6,400 on the phone); the scroll shows its top part.
- A page too short to scroll is shown still for a moment; ask the agent to add a move or a cursor.
- The call to action is a best guess from the buttons near the headline. Check it, and tell the agent if it picked
  the wrong one.
- The logo is not downloaded, only its address is saved; add the picture yourself if you want it in the video.

## Related

- [AI agents](./ai-agents.md): connecting Claude Code, Codex or Cursor to Kinetic Scenes.
- [Beats](./beats.md): the outline the headline, list and close are built from.
- [The start screen](./start-screen.md): **A website** from the Studio's own AI assist.
