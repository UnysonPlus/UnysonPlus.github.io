---
sidebar_position: 11.36
title: Shade Picker
slug: /shade-picker
description: A colour picker for WordPress product photos. Visitors click a shade and the product changes colour in the photo itself, with its folds, shadows and shine kept. One photo shows a sofa, a lipstick or a nail polish in every colour it comes in.
keywords: [shade picker, product colour picker, product color swatches, wordpress color swatches, recolour product photo, change product color, colour variations, virtual try on]
---

# Shade Picker

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Shade Picker in the **Animation Engine** group.
Sites that already use it keep it. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

**Shade Picker** shows one product photo in **every colour the product comes in**. A visitor clicks a shade and the new colour spreads across the product from the point they clicked. The photo itself is recoloured, so folds, shadows and shine stay where they were. The wall or backdrop behind the product can change with it, and so can the text and the button beside it.

You take **one photo**, not one for each colour, and you type the colours in.

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/shade-picker/)**: a sofa in two rooms and a lipstick.

<img src="/img/animation-engine/shade-picker/spread.webp" alt="A living room photo with the sofa recoloured teal and the wall pale mint, the name of the shade and six colour buttons beside it" width="800" />

## Where to find it

Builder palette → **Animation Engine** → **Shade Picker**. It needs the Animation Engine extension, version 1.5.97 or later.

## What it is for

- **Beauty**: nail polish, lipstick, hair colour.
- **Furniture and fabric**: a sofa, a chair, curtains, cushions.
- **Paint and walls**: the same room in each paint colour.
- **Anything sold in several colours**: trainers, bags, bikes, phone cases.

If the **shape** of the product changes between options, use separate photos, or the [Product Builder](/animation-engine/product-builder).

## Set it up

1. Add the element to a Section of its own.
2. Choose the **product photo**.
3. Choose **What to recolour**: a picture that says which part is the product (next section).
4. Add your **shades**: a name, a colour, and if you like a backdrop colour, a line of text and a button.

The first shade usually has no colour, which shows the photo as it was taken.

## Tell it what to recolour

<img src="/img/animation-engine/shade-picker/mask.webp" alt="Three pictures side by side: the original photo, its mask with the sofa in green, the wall in black and the floor and shelves in red, and the recoloured result" width="800" />

The second picture has the **same size and framing** as the photo. Use whichever is easier to make:

- **A cut-out**: the photo with everything except the product made transparent, as a PNG or WebP. Only the product can change colour.
- **A mask**: a flat picture painted in three colours. **Green** (or white) is the product, **black** is the backdrop, and **red** is never touched: skin, wooden legs, the floor, a gold case.

Keep the edges soft by one or two pixels. Any photo editor can paint a mask, and the AI Dev Kit can cut a product out for you.

**Check the dark gaps**, such as the shadow between two fingers or under a chair. If a piece of shadow is marked red, it keeps its old colour and shows up as a grey or brown patch as soon as the backdrop changes.

For an exact outline of something difficult, like a hand, take the **same shot twice**: once on light grey and once on a strongly coloured backdrop, with nothing else moved. Whatever looks the same in both photos is the subject, and whatever changed is the backdrop, even in deep shadow. An AI agent can turn the two photos into the mask.

### Photos that work best

- The product in **one clear, even colour**. A middle tone (red, blue, green, mid-grey) can become almost anything. Pure black and pure white have the least room.
- **A plain, light, neutral backdrop** if the backdrop should change too. A strong red or orange backdrop can look blocky when it turns pale, because a compressed photo keeps little detail in strong colours.
- **2000 to 2560 pixels wide** for the full screen layout.

Grey, white and black products work as well. The element recolours them by brightness instead of by colour, and picks the method by itself.

<img src="/img/animation-engine/shade-picker/grey.webp" alt="The same grey sofa four times: as photographed, in green, in orange and in cream" width="800" />

## Picture tab

| Option | What it does |
|---|---|
| **Photo** | The photo with the product in it. |
| **What to recolour** | The cut-out or mask above. Without it, visitors see the plain photo and a list of the shades. |
| **Starting picture** | Optional. A picture of the photo in the shade shown first, shown until the effect has started. See [Starting picture](#starting-picture). |
| **Product colour in the photo**, **Backdrop colour in the photo** | Leave empty: they are measured from the photo. Set one only when every shade comes out too light or too dark. A darker value makes the shades lighter. |
| **Layout** | **Full screen** puts the text on the photo. **Side by side** puts the photo next to the text, for a product page. |
| **Edge to edge** | Full screen only. The photo fills the width of the window. |
| **Text side**, **Text height**, **Text width** | Where the text stands and how wide it is. |
| **Height** | Full screen only, as a percentage of the screen. When a site header stands above the element, the header is taken off, so the whole photo fits on the first screen. |
| **Keep in view: across / down** | Which part of the photo stays when the screen crops it. |
| **On narrower windows: across** | Full screen only. The same for a small laptop or a tablet on its side, where the text has less room: use it to move the product away from the text. Empty uses the setting above. |
| **Phones: part of the photo shown**, **Phones: centred on** | Full screen only. How much of the photo's width a phone shows, and the point in its middle. |

<img src="/img/animation-engine/shade-picker/beside.webp" alt="The side by side layout: a sofa in wine red on the left, the shade name and six colour buttons on the right" width="660" />

## Shades tab

| Option | What it does |
|---|---|
| **Name** | Shown large when the shade is chosen. |
| **Text** | A line under the name. |
| **Product colour** | Empty keeps the photo's own colour. |
| **Backdrop colour** | Needs a mask with a black area. Empty keeps the photo's own backdrop. |
| **Text colour** | Empty picks white or near-black, whichever reads better on the backdrop. |
| **Spot on the photo** | Left, top, width and height in percent, such as `49.9, 62.2, 9.3, 30.8`. That area of the photo picks the shade: the bottles in a row of nail polishes, for example. |
| **Button**, **Button link** | Each shade can have its own button, such as a link that adds that variation to the cart. |

Below the list:

| Option | What it does |
|---|---|
| **Shown first** | The number of the shade the photo opens with. |
| **The first shown name is** | Its heading level. Choose H1 when the element opens the page. |
| **Colour buttons** | Shown only when the photo has no spots, or always. |
| **Names under the spots** | Writes each shade's name under its spot. |
| **Fill in a form field** | A CSS selector, such as `[name="shade"]`. The chosen name is written into that field, so an order or enquiry form knows the colour. |

## Second Picture tab: try it on

A second photo, such as a close-up or the product in use, can sit behind a button ("Try it on", "Back"). It has its own mask and takes the same shade. It needs the same proportions as the first photo.

The two photos cross-fade, or a short **clip** can carry the visitor from one to the other: a hand turning over, a camera moving closer. The clip is recoloured while it plays. It is one video with three pictures stacked on top of each other: the film, the parts to keep (white), and the product (white). With [FFmpeg](https://ffmpeg.org/), this makes it from three films of the same size, and adds the way back:

```
ffmpeg -i film.mp4 -i keep.mp4 -i product.mp4 -filter_complex "[0][1][2]vstack=inputs=3,split[a][b];[b]reverse[r];[a][r]concat=n=2:v=1" -an -c:v libx264 -crf 22 -pix_fmt yuv420p -movflags +faststart turn.mp4
```

Enter the film's length in seconds in both **The move ends at** and **The way back starts at**. The first frame must match the first photo, and the last frame the second.

## Phones, keyboards and reduced motion

On a phone the photo comes first and the text goes under it, on the backdrop's colour.

<img src="/img/animation-engine/shade-picker/phone.webp" alt="The Shade Picker on a phone: a cream sofa in front of an olive wall, with the name, text and colour buttons below" width="390" />

Every shade is a real button that works with the keyboard, and Escape leaves the second photo. Visitors who ask their device for **less motion** get the new colour without the spread, and the clip is never loaded.

The photo is a normal image in the page, so search engines see it. If the browser cannot recolour it, visitors get the photo and a list of all the shades with their texts and buttons.

## Speed

**Colour spread**, on the Advanced tab, sets how long a new colour takes to cross the photo (850 ms by default).

Nothing is drawn while nothing changes. The second photo loads when the element comes on screen, and the clip only when the visitor first moves over, touches or tabs into the element.

**The canvas starts on the visitor's first action** (since Shade Picker 1.0.1). While the page loads, the element fetches and measures the photo and shows its controls, but it does not create its WebGL canvas. The canvas is made the first time the visitor does anything on the page: moves the pointer, touches the screen, scrolls or presses a key. Until then the [starting picture](#starting-picture) (or the plain photo) shows the same view, so nothing looks different.

Why: the first frame of a WebGL canvas can hold the page up for a tenth of a second or more on a computer that has no graphics card and draws it on the processor. Doing that work while the page loads slows the load for those visitors and shows up as blocking time in a speed test.

What to know:

- A shade picked before the canvas exists (a tap on a phone as the very first action, or a key press) starts the canvas, and the colour then spreads from the picked spot as usual, a moment later.
- **Try it on** before the canvas exists starts it first, then turns to the second picture.
- Without a starting picture, the plain photo shows until the first action, in its own colour and not in the starting shade. Set a **Starting Picture** when the starting shade is not the photo's own colour.
- When WebGL turns out not to work on the first action, the element falls back to the plain photo and the list of shades at that point.

## Starting picture

When the page opens, the browser first shows the plain photo. The effect needs a moment to start (a second or so on a slow phone), and only then does the photo take the colours of the shade shown first. If that shade changes the backdrop, the whole first screen changes colour a moment after the page appeared. Visitors see a flash of the wrong colour, and speed tests count the screen as unfinished until then, which lowers the Speed Index.

A **Starting picture** removes that change. It is a picture of the photo as it looks once the effect has started: the same size and framing, already in the colours of the shade shown first. The element shows it over the plain photo from the first moment, and takes it away once the canvas shows the same view. From then on everything works as before.

How to make one:

1. Set up the element without a starting picture and open the page.
2. Save a picture of the photo as the page draws it, at the photo's own size and shape, without the text, spots or buttons over it. A screenshot of the element in a window with the photo's own width-to-height ratio works; so does recolouring the photo in an image editor, if the result matches.
3. Save it in the same format and about the same quality as the photo (WebP or JPEG), upload it under **Picture › Starting picture**, and reload: nothing should move or change colour when the effect starts.

Good to know:

- It is optional. Without it the element works as it always has.
- Make it again whenever the photo, the mask, the shade shown first or that shade's colours change. An old one shows the old colours for a moment and then jumps to the new ones.
- It costs one more picture download. The plain photo is still needed, because the effect draws from it.
- When the effect cannot run (no WebGL), the starting picture is not shown: visitors get the plain photo and the list of shades.
- With a backdrop colour set as a plain colour (a hex or `rgb()` value) on the shade shown first, the text and button over the photo also have their final colours from the first moment, with or without a starting picture. With a theme colour they are set when the effect starts.

Needs Animation Engine 1.6.19 or later.

## Events and your own code

The element sends `upw:shade-change` each time a shade is chosen (it bubbles to `document`):

```js
document.addEventListener('upw:shade-change', function (e) {
  console.log(e.detail.index, e.detail.name);
});
```

`window.upwShadePicker(scope)` starts any Shade Picker added to the page later.

## Limits

- The colour you type is what the **lit part** of the product becomes. Shadows are darker and highlights lighter, as in the photo, and a screen never matches paint or fabric exactly: say so near the button if the exact colour matters.
- A very light shade on a dark product shows the photo's noise. Check it by eye, or start from a lighter product.
- One product colour and one backdrop colour for each shade. Patterns are not added.
- The photo, mask and clip must be on the **same domain** as the page. Browsers refuse to read pictures from another one, and the element then shows the plain photo and the list.
