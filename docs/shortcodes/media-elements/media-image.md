---
title: Image
sidebar_position: 48
---

# Image

A standalone image with optional click-through link and explicit width/height sizing. Its options are organized across the **Content**, **Styling**, **Animations**, and **Advanced** tabs.

<img src="/img/shortcodes/media-image-backend.png" alt="Image on the Page Builder canvas" width="936" />

:::tip[💡 Web dev tip: size images to stop "layout shift"]
Give every image its real width and height (or an aspect ratio) so the browser reserves the space **before** it loads — otherwise text jumps around as images pop in, which annoys readers and hurts your Core Web Vitals (CLS) score. UnysonPlus sets these and lazy-loads off-screen images. [MDN: the img element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img)
:::

## Live demo

**▶ [See the Image live on the demos site](https://demos.unysonplus.com/shortcodes/media-image/)** — an interactive example you can click through.

## Content

<img src="/img/shortcodes/media-image-content.png" alt="Image options panel — Content tab" width="750" />

- **Choose Image** — upload a new image or pick one from the media library. Source of truth is a WordPress attachment, so the alt text comes from the media library (never from the URL). Pick a source larger than the display size below so it stays sharp.
- **Width** — a unit-input (number + unit; choices `px`, `%`, `vw`, `rem`, `em`; default `300px`). Applied as inline CSS so any unit previews correctly. When **both** Width and Height are in `px`, the source image is cropped to that exact size server-side via `fw_resize`, and the px value also becomes the HTML `width` attribute (reduces layout shift). Non-px units only scale the display. Leave Height empty to keep the aspect ratio.
- **Height** — a unit-input (choices `px`, `%`, `vh`, `rem`, `em`; default `200px`). Same crop/scale rules as Width. Leave the number blank to let the height follow the width.
- **Crop on Smaller Screens** — optional, per device (Desktop / Tablet / Phone, with the device switcher): a different crop shape on smaller screens. **Aspect Ratio** and **Crop Position** stay the large-desktop picture; for example 16:9 on desktop, **1:1** on tablets and **3:4** on phones. Each device downloads its own pre-cropped file, and the box takes that device's shape. *Same as the larger screen* inherits; *Original shape* means no crop. Not used with Fit = Contain.
- **Tablet & Phone Image** — optional: a different photo for tablets and/or phones, for pictures that do not crop well. Empty = crop the main image automatically. How it works: [Responsive images](../../developers/responsive-images.md).
- **Displayed Width (sizes)** — optional. How wide the image is really shown, so each screen downloads the right file. Leave it blank unless the image is shown much smaller than its file. See [Displayed width](#displayed-width-sizes) below.
- **Image Link** — optional full URL (e.g. `https://example.com/page`) that wraps the image in an anchor. Blank renders a plain, non-linking image.
- **Open Link in New Window** — switch (`_blank` / `_self`; default `_self`). When on, the link opens in a new tab and gets `rel="noopener noreferrer"`. Has no effect unless an Image Link is set.

### Displayed width (sizes) {#displayed-width-sizes}

*Since Shortcodes 1.16.81.*

WordPress saves every uploaded image in several sizes, and the browser chooses one of them. To choose, it needs to know how wide the image will be on the screen. By default WordPress tells it "as wide as the file" (for a 313 px file: `(max-width: 313px) 100vw, 313px`). That is right for most images.

It is wrong when the image is shown much smaller than its file. A tall photo in a narrow column may be drawn only 136 px wide on a phone. The browser still believes it is 313 px wide, doubles or triples that for a sharp phone screen, and downloads the largest file. The page loads more slowly and the picture looks no better.

**Displayed Width (sizes)** lets you state the real width. It is the value of the image's `sizes` attribute:

```
(max-width: 760px) 34vw, 313px
```

Read it as: on screens up to 760 px wide the image takes 34% of the screen width; on anything wider it is 313 px. Write as many conditions as you need, separated by commas; the last one has no condition.

How to find the values:

1. Open the page on a phone-sized screen and on a desktop-sized one (the browser's device toolbar is enough).
2. Measure how wide the image is drawn on each. Divide the phone width by the screen width to get the `vw` value (136 px on a 400 px screen is 34vw).
3. Enter the value, save, and check in the browser's Network panel that the phone now downloads a smaller file.

What it does and does not do:

- It changes only **which file is downloaded**. The image's size and position on the page do not change; set those with Width, Height or your CSS.
- It also applies to the tablet and phone pictures of **Crop on Smaller Screens** / **Tablet & Phone Image**, and to the preload of a High priority image.
- A value that is too small makes the image blurry; a value that is too large wastes the saving. When unsure, leave it blank.
- Only letters, digits, spaces and `( ) % . , : + * / -` are kept; anything else is removed.

One measured example: a page whose first photo was shown 136 px wide on phones was downloading a 69 KB file. With the value above, phones took the 37 KB file and the photo was on screen with the first paint.

## Styling

<img src="/img/shortcodes/media-image-styling.png" alt="Image options panel — Styling tab" width="750" />

- **Image Style** — a live-preview picker of the reusable **Image Style presets** (crop ratio, corner radius, shape mask, filter, scrim), managed in **Theme Settings → Components → Image Styles**.
- **Background Color** — compact color picker (a `bg-*` preset or a custom hex) applied to the wrapper. With padding, this renders a colored frame around the image.
- **Margin & Padding** — spacing control. All Sides applies to every side at once; any per-side value (Top, Right, Bottom, Left) overrides it for that direction.

## Animations

Standard entrance-animation controls (effect, duration, delay, offset).

## Advanced

Custom CSS class/ID, responsive visibility toggles, custom attributes, and margin/padding.
