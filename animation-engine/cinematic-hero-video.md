---
sidebar_position: 19
title: Cinematic 3D hero video
description: Put a film-like 3D shot in a WordPress hero without slowing the page - make it with three.js and your AI agent, render it to a small video, and let Unyson+ show the poster first, then a progress ring, then play.
keywords: [three.js, cinematic, 3d hero, hero video, background video, video loader, progress, poster, play button, lazy load, ai agent, skill]
---

# Cinematic 3D hero video

A landscape at sunrise with mist, sunbeams and real depth looks like film, but drawing it live takes a strong graphics
card, and most visitors do not have one. So make it once as a 3D scene, **render it to a short video**, and put the
video behind your hero. Every visitor gets the same picture, phones included.

<img src="/img/animation-engine/cinematic/hero-loading.webp" alt="A hero with a 3D landscape: the poster is showing and a round progress ring in the corner reads 61 percent" width="960" />

## The hero: poster, progress, play

In a Section (or any Flexbox), open **Background > Video**:

1. Choose the **MP4** (and a WebM if you have one).
2. Choose a **Poster**: the video's first frame, so the change from picture to video cannot be seen.
3. Set **Loading**:

| Loading | What the visitor sees |
|---|---|
| **Play as soon as possible** | The way it has always worked: the video downloads with the page and starts when it can. Good for small clips. This is the default, so existing pages do not change. |
| **Poster and progress, then play** | The poster at once. After the rest of the page has loaded, a ring fills as the video downloads, then the video plays by itself. |
| **Poster and progress, then a play button** | The same, but the ring turns into a play button and the video waits for the visitor. |

4. Pick the **Button position**: bottom right, bottom left, bottom center or center.

<img src="/img/animation-engine/cinematic/hero-playing.webp" alt="The same hero with the video playing and a pause button in the corner" width="960" />

### What it takes care of

- **The page comes first.** The video starts to download only once the page has finished loading and the section is near
  the screen, so it does not compete with your text, fonts and pictures.
- **No stutter.** The whole file is downloaded before it plays.
- **Visitors can stop it.** The ring becomes a play / pause button, which also works from the keyboard. In the center
  position it hides while the video plays and returns on hover or focus.
- **Reduced motion and data saving are respected.** Those visitors get the poster and a play button, and nothing is
  downloaded until they press it.
- **Nothing breaks.** If the file is missing, the poster stays and the button goes away. If the browser refuses to
  autoplay, the play button is offered instead.
- **The ring is visible straight away.** On a full-height hero under a site header, the button moves up to the bottom of
  the first screen.

### Limits

- It works with **uploaded files**. An External Video URL (YouTube, Vimeo) and the **Fixed** site background keep loading
  the usual way.
- Background video is always silent.
- With no poster, the section shows only its background color while the video loads.
- A wide video is cropped at the sides on a phone. Keep the subject near the middle, or keep words out of the picture.

## Making the shot

**With Blender:** see [Blender tools](/animation-engine/blender-tools), which renders a loop with its poster.

**With three.js and an AI agent:** we recommend the free, MIT-licensed
[three.js cinematic skill](https://github.com/michaelheina/threejs-cinematic-skill-for-agents). It teaches an agent
(Claude Code, Codex and the like; each has its own plan) how to get a film look: lens blur, glow, film color and grain,
clouds, mist and sunbeams. The shot on this page started from its example. It is optional and not part of the AI Dev
Kit: you install it yourself.

```bash
git clone https://github.com/michaelheina/threejs-cinematic-skill-for-agents
cp -r threejs-cinematic-skill-for-agents/skills/threejs-cinematic-scenes ~/.claude/skills/
```

Then ask: "Use the three.js cinematic skill to make a 9-second shot of *(your scene)* for my hero, and render it to an
MP4 with a poster." The AI Dev Kit's `docs/cinematic-3d.md` tells the agent how to render it and how to place it.

**What to expect:** the 9-second shot here took 3 minutes 21 seconds to render at 1920 x 1080 on a GTX 1660 Ti, and came
out at 2.5 MB.

### Use it when, and when not

| Good for | Use something else |
|---|---|
| One showpiece hero, a video opener, a launch page | A product visitors turn around: [Model Viewer](/animation-engine/model-viewer) |
| Landscapes, weather, big slow camera moves | A light animated backdrop: the [WebGL Object](/animation-engine/webgl-object) and section backgrounds |

### Play once, or loop?

If the camera ends somewhere else than it started, turn **Loop video** off: the shot plays once and rests on its last
frame. Loop only a shot whose last frame matches its first. Fading the end into the start shows everything twice for a
moment, which is ugly on a logo or words.
