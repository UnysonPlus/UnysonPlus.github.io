---
sidebar_position: 8.8
title: Preloader
slug: /preloader
---

# Preloader / Page Loader

:::tip[Try it live]
Preview all 16 loader styles in the **[Preloader playground](./playground.mdx)** — pick a style,
set the colours, logo and timing, and watch it fade away to reveal the page.
:::

Show a **full-screen loading screen until the page is ready**, then animate it away. Sixteen built-in styles plus your own code, configured once site-wide. The overlay is printed at the very top of the page so it covers content from the first paint, and it's removed on load (after a minimum display time). Distinct from [Page Transitions](../page-transitions/index.md), which animate *route changes* — this is the *first* load.

## Live demo

**→ [See it in the Animation Engine demos](https://demos.unysonplus.com/animation-engine/preloader/)** — an interactive showcase you can explore.

## Where to find it

**Theme Settings → Site-wide UX → Preloader** → turn on **Enable preloader** and pick a style.

## Styles

Seventeen to choose from: sixteen built-in styles, plus **Custom (code)**.

| Style | What it shows |
| --- | --- |
| **Spinner** | A rotating ring. |
| **Dual ring** | Two counter-rotating rings. |
| **Gradient ring** | A conic-gradient ring that spins. |
| **Bouncing dots** | Three bouncing dots. |
| **Fading dots** | Eight dots fading around a circle (the classic OS spinner). |
| **Orbit** | A dot circling a track. |
| **Equalizer bars** | Five bars pumping like an audio meter. |
| **Pulsing grid** | A 3×3 grid pulsing in a wave. |
| **Pulse** | A single disc growing and fading. |
| **Ripple** | Expanding concentric rings. |
| **Flip square** | A square flipping in 3D. |
| **Progress bar** | An indeterminate sweeping bar. |
| **Progress ring (%)** | A circular ring that fills toward 100 with the number inside. |
| **Counter (%)** | A big number that counts up toward 100 as the page loads. |
| **Curtain** | Two panels that slide apart to reveal the page. |
| **Logo pulse** | Your logo, gently pulsing (needs a logo below). With a **Logo reveal** set, the logo plays its reveal instead. |
| **Custom (code)** | Your own loader, from three code boxes (see below). |

:::info[Replaces the theme's preloader]
The UnysonPlus theme has its own basic preloader under the same **Site-wide UX** tab. When the Animation Engine is **active**, this richer one takes over and the theme's stands down automatically — so the two never stack. With the engine deactivated, the theme still provides its own "Site-wide UX" tab (Preloader · Scrolling · Scroll to Top), so nothing is lost.
:::

## Options

| Option | Notes |
| --- | --- |
| **Background** | The overlay colour (and the curtain panels). |
| **Accent** | Spinner / bar / dots / counter colour. |
| **Logo** *(optional)* | Shown above the animation — and centred for the Logo pulse style. A picture, or an **animated logo** (see below): an SVG with its own animation, a Lottie (`.json`), a Rive (`.riv`) or a short muted video (`.mp4` / `.webm`). |
| **Logo reveal** | How a plain logo appears: *Draw the outline, then fill*, *Letter by letter*, *Wipe in*, *Open from a circle* or *Pop in* (default *None*: the style decides). See [Logo reveal](#logo-reveal). |
| **Wipe from** | For *Wipe in*: Left (default), Right, Bottom (moving up) or Top (moving down). |
| **Animated logo plays** | *Once, then holds its last frame* (default) or *On a loop*. For Lottie, Rive and video; an SVG plays as its file says. |
| **Wait for the animation to end** | Keep the screen up until the animated logo has played once, but never more than 3 seconds from the start. Off (default): the screen leaves when the page has loaded. |
| **Reveal / SVG animation length (s)** | How long the logo reveal runs, or how long an animated SVG runs so the preloader knows when it has ended (0.3–3, default 1.2). |
| **Still logo** *(optional)* | A plain picture of the animated logo's final frame: it shows at once while the animation loads, and alone on phones, slow connections and for visitors who ask for less motion. |
| **Minimum display (s)** | Keep the loader up at least this long so it never just flashes (0–4, default 0.4). |
| **Fade out (s)** | How long the exit fade / curtain slide takes (0.2–1.5, default 0.5). |
| **Fly the logo into the header** | When loading ends, the logo flies to the header logo and lands exactly on it while the screen fades (see below). Off by default. |
| **Logo flight (s)** | How long the flight takes (0.3–2, default 0.9). |
| **Header logo selector** *(optional)* | Leave empty to find the header logo by itself; set a CSS selector when a custom header uses its own markup. |

### Animated logo {#animated-logo}

The **Logo** can be a moving logo as well as a picture. Four kinds of file work:

| File | How it plays | Cost to the page |
| --- | --- | --- |
| **SVG with its own animation** (CSS keyframes or SMIL inside the file) | Plays by itself. A plain SVG is treated as a picture (the Logo pulse style pulses it). | None. |
| **Video** (`.mp4` or `.webm`) | Muted, inline. A WebM with transparency (VP9 + alpha) sits on the background with no box. | None measurable; keep it small (under ~300 KB). |
| **Lottie** (`.json`) | The Lottie player (168 KB) loads only when the preloader uses it. | Very little on a computer. Phones get the **Still logo**. |
| **Rive** (`.riv`) | The Rive player (about 2.4 MB with its WebAssembly) loads only when the preloader uses it. | Heavy: in our test it cost a desktop PageSpeed run about 25 points. Phones get the **Still logo**. |

- **Speed comes first.** The loading screen must never slow the page down, so the Lottie and Rive players are never
  loaded on phones, on slow connections or with Save-Data: those visitors see the **Still logo** (or, with none set,
  the header logo). For a site that has to score 100 in PageSpeed, use an animated SVG or a video. Use Rive only when
  its interactivity is worth the weight.
- **Uploading.** SVG, video and `.riv` files upload as usual. Lottie `.json` files upload for administrators, and only
  when the file really is a Lottie animation (other JSON files are still refused).
- **Once or on a loop.** *Once* stops on the last frame, which is what flies to the header. *On a loop* keeps playing,
  and the logo is paused on its current frame when the flight starts.
- **The page is never held.** By default the screen leaves when the page has loaded, wherever the animation is. With
  **Wait for the animation to end** it stays until the logo has played once, but never more than 3 seconds from the
  start (or the **Minimum display**, if that is longer).
- **Flight.** The animated logo itself flies to the header (a copy would start its animation over). It lands with its
  drawn part on the header logo's height, centred on it.
- **Size.** The animation is fitted, never stretched, into a 220 × 120 px box. Change it in your CSS with
  `--pl-logo-w` and `--pl-logo-h` on `.upw-preloader`.
- **Less motion.** Visitors who ask for less motion see the **Still logo** (the player is not loaded). With no Still
  logo, a Lottie shows its last frame and a video its last frame; the screen then just disappears.
- **Kinetic Scenes** can export a logo reveal as a transparent WebM, which works here as it is.

### Logo reveal {#logo-reveal}

A plain logo (a picture or a still SVG) can appear with a short reveal instead of just being there. The five reveals
are the same ones, under the same names, as Kinetic Scenes' logo reveals (`draw`, `letters`, `wipe`, `circle`, `pop`).

<img src="/img/animation-engine/preloader/logo-reveals.webp" alt="The five logo reveals, frame by frame from left to right: Draw traces the outline in the accent colour and then fills in; Letter by letter raises each letter in turn; Wipe in uncovers the logo from the left; Open from a circle grows from the centre; Pop in scales up from smaller" width="1110" />

| Reveal | What it does | Needs |
| --- | --- | --- |
| **Draw the outline, then fill** | Traces every shape's outline in the **Accent** colour over the first 70% of the reveal, then fills the logo in its own colours as the outline fades. A shape that has its own outline keeps it. | An SVG logo. A picture fades in instead. |
| **Letter by letter** | Each letter rises a little and fades in, one after another (the stagger takes 55% of the reveal). | An SVG with each letter as its own shape (an outlined wordmark exported from a design tool usually is). With no logo set, the header's text logo is split into letters. A picture fades in instead. |
| **Wipe in** | Uncovers the logo from one side (**Wipe from**). | Any logo. |
| **Open from a circle** | The logo opens from a small circle in its centre. | Any logo. |
| **Pop in** | The logo grows from 60% with a slight overshoot. | Any logo. |

**See it live:** each reveal plays on the [Preloader Reveals demo page](https://demos.unysonplus.com/animation-engine/preloader-reveals/):
[Draw](https://demos.unysonplus.com/animation-engine/preloader-reveals/#plr-draw),
[Letter by letter](https://demos.unysonplus.com/animation-engine/preloader-reveals/#plr-letters) (an SVG wordmark, and a
header text logo with no logo set),
[Wipe in](https://demos.unysonplus.com/animation-engine/preloader-reveals/#plr-wipe) (from the left and from the bottom),
[Open from a circle](https://demos.unysonplus.com/animation-engine/preloader-reveals/#plr-circle),
[Pop in](https://demos.unysonplus.com/animation-engine/preloader-reveals/#plr-pop) and
[on phones](https://demos.unysonplus.com/animation-engine/preloader-reveals/#plr-phones).

- **It plays once, from the first paint.** The reveal is plain CSS in the page, so it starts as soon as the loading
  screen shows, needs no script and costs nothing on PageSpeed. (On our test page, mobile and desktop Performance,
  Total Blocking Time and layout shift were the same with and without a reveal; Accessibility stayed at 100.)
- **The screen waits for it.** The loading screen stays until the reveal has finished, then the logo flies to the
  header (when **Fly the logo into the header** is on). It never waits past 3 seconds from the start (or the
  **Minimum display**, if that is longer), and it never shortens your **Minimum display**.
- **Length.** **Reveal / SVG animation length** sets how long it runs (default 1.2 s; about 1 s feels brisk).
- **How Draw and Letter by letter work.** The SVG file is written into the page (so its shapes can move), cleaned
  first: scripts, event attributes, outside links, embedded pictures and animation tags are removed, its ids are made
  unique and its own styles apply only to the logo. A file over 300 KB, or one that cannot be read, fades in instead.
- **No logo set?** With **Fly the logo into the header** on, the loading screen shows the header logo, and the reveal
  plays on it: a text logo can rise letter by letter; a picture fades in for Draw and Letter by letter.
- **Less motion.** Visitors who ask for less motion see the finished logo at once, with no wait.
- **An animated logo** (an SVG with its own animation, Lottie, Rive or video) plays itself; the reveal setting is
  ignored for it.
- An SVG logo that has a viewBox but no width or height now gets its size from the viewBox, so it no longer
  disappears on the loading screen.

### Logo flight into the header

Turn on **Fly the logo into the header** and the loading screen stops feeling like a separate screen: when the page is
ready, the logo on the loading screen shrinks and moves to the header logo, landing on it to the pixel, while the
screen fades away behind it. Then the real header logo takes over, so nothing jumps.

- **Which logo flies.** The **Logo** set above. When none is set, the loading screen shows a larger copy of the header
  logo itself (an image or a text logo, in the header's own font and colour), so the flight works with no extra setup.
- **Where it lands.** The visible header logo: an image logo, the icon mark, or the site title text. Sticky and
  transparent headers work, and on a phone it lands on the smaller phone logo. For a hand-built header, give its logo
  a CSS selector in **Header logo selector**.
- **Timing.** The flight starts when the screen starts to fade (after **Minimum display**) and lasts **Logo flight**;
  the screen stays until the logo has landed. A curved ease (fast in the middle, soft at both ends) makes it read as one
  movement.
- **Skipped when it can't help:** for visitors who ask for reduced motion (the screen just disappears), with the
  **Custom (code)** style, and when no visible header logo is found (the screen then fades as usual).
- The logo is scaled evenly, never stretched: a wide wordmark keeps its shape and is centred on the header logo.

### Custom (code)

Pick **Custom (code)** to build your own loader. Three boxes appear:

| Option | Notes |
| --- | --- |
| **Custom HTML** | The loader's markup, placed inside the overlay. |
| **Custom CSS** | Added in a `<style>` tag. The overlay sets `--pl-bg` and `--pl-accent` (your **Background** and **Accent**), so your CSS can use the same colours. |
| **Custom JS** | Runs after the markup. Call `window.upwPreloaderDone()` to dismiss the loader early; otherwise it fades on page load like the other styles (honouring **Minimum display** and **Fade out**). |

The code is output as written on the front end, so only administrators should edit it.

## When the preloader ends

As the loader starts to fade, the page gets the event **`upw:preloader-done`** (on `document`) and
**`window.upwPreloaderEnded`** becomes `true` (Animation Engine 1.6.43 and later). Elements with an entrance wait for it,
so their first move is not lost behind the loader: [Light Sweep](/animation-engine/light-sweep) starts its sweep then.
Your own code can do the same:

```js
function start() { /* your entrance */ }
if (!document.querySelector('.upw-preloader') || window.upwPreloaderEnded) start();
else document.addEventListener('upw:preloader-done', start, { once: true });
```

## Performance & accessibility

- **Front end only**, and its CSS/JS **load only when enabled**.
- The overlay is hidden from screen readers (`aria-hidden`) and never takes the keyboard focus.
- An animated logo's player (Lottie or Rive) loads only when that file is chosen, and never on phones or slow connections.
- Locks page scroll while visible and **always releases** — a safety timeout removes the loader even if a resource stalls, so it can never trap the page.
- **Reduce motion** — the animated indicators hold still and a logo reveal shows the finished logo at once; the loader still appears and clears.
- A **logo reveal** is CSS that runs from the first paint: no script, no extra file, no cost to PageSpeed.

:::tip[Brand moment]
Set the **Background** to your brand's dark colour, add your **Logo**, and pick **Curtain** — the page opens like a stage. Keep **Minimum display** around 0.4–0.6s so it reads as intentional, not slow.
:::
