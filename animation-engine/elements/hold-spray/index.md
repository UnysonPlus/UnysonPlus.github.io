---
sidebar_position: 12.99
title: Hold to spray
slug: /hold-spray
description: A button the visitor holds. Mist comes out of the product towards them, the picture shows the button going down, a number counts the presses down and the glass empties. Over the last picture of a Scrollytelling film, or over a still picture.
---

# Hold to spray

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Hold to spray in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A button the visitor holds to try the product. Each press puffs a cloud of mist out of the nozzle in your picture, towards
the visitor, with small drops falling out of it. The picture shows the button going down while it is held, a big number
counts the presses that are left, the line under it changes as the number drops, and the liquid in the glass goes down.
A **Fill it up again** link puts it back.

It is made for a perfume or a pump spray, and works for anything pressed: a soap dispenser, a water sprayer, a pump
bottle of oil, a hand cream.

It goes in one of two places:

- **The last scene of a [Scrollytelling](/animation-engine/scrollytelling) Full-screen Stage** whose backdrop is a film
  (an image sequence). The camera arrives at the product as the visitor scrolls, and the button appears with the last
  picture. Everything is drawn over that picture.
- **On its own, over one still picture** that you choose in the element.

*Needs Animation Engine 1.6.34 or later.*

<img src="/img/animation-engine/hold-spray/examples.webp" alt="Left, a computer view of the last picture of a scroll film: a perfume spray on a misty background, a soft white cloud of mist coming out of the nozzle, the Hold to spray button on the left and the big number 87 on the right with the line 'presses left. That is plenty.' and the link 'Fill it up again'. Right, the same on a phone: the spray in the middle with mist around the head, the number and the line on the right and a wide Hold to spray button at the bottom." width="796" />

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/hold-spray/)**.

## Add it

Builder palette → **Animation Engine** → **Hold to spray**.

**In a Stage:** build the Scrollytelling Section (Flexbox or classic) with one item or column per scene, give it a
**Backdrop: Image sequence** that ends on your product, and put Hold to spray in the **last** scene. Leave its
**Still picture** empty: it uses the film's last picture. Then fill in the **Pressed pictures**, the **Nozzle** point
and, if you have them, the **Levels** of the glass.

**On its own:** add it anywhere and choose a **Still picture**. The button and the number sit on the picture (under it
on phones).

## Content

| Option | Notes |
| --- | --- |
| **Button label** | Default *Hold to spray*. One press at once, then one every 0.42 seconds while it is held |
| **Button Preset** | A Button Preset from **Theme Settings → General → Buttons**, so the button matches the site. None = the theme's plain button |
| **Presses in a full one** | The number it counts down from, 1–500, default 90 |
| **Amount per press** | Used by `{ml}` in the lines: presses left × this, with one decimal. Default 0.1 |
| **The line under the number** | One line per row, written `from this many presses \| say this`. The row with the highest number that is not above the presses so far is shown. `{left}` = presses left, `{used}` = presses so far, `{ml}` = what is left in ml |
| **Refill button** | Default *Fill it up again*. Appears after the first press and fills it back up in about a second. Empty = no refill button |
| **Refill link text / address** | Optional: a link to buy a refill, shown once it is empty |
| **Layout** | **Button left, number right** (default), with a gap in the middle for the product, or **One under the other**. Phones always put the number above a wide button at the bottom |
| **Gap in the middle** | Split layout: the % of the width kept free for the product, default 34 |

The default lines, for a 90-press bottle:

```text
0 | presses in a full glass
1 | presses left, {ml} ml
3 | presses left. That is plenty.
7 | presses left. People will notice.
14 | presses left. Please open a window.
31 | presses left. The rest is out of sight.
46 | presses left. Please open a window.
90 | All gone. Time for a new glass.
```

## Pictures

| Option | Notes |
| --- | --- |
| **Still picture** (+ for phones, alt text) | Only when it is **not** in a Stage with a film. The picture everything is drawn over |
| **Shape** | Still picture only: the picture's own shape, **Full screen height**, or **Fill the height of its column** |
| **Pressed pictures** (or a **.zip**) | The pictures that come after the film's last one, the button going down: usually 3 (a little, more, all the way). Made the same size as the film's pictures. While the button is held the picture goes to the last one with each puff and settles on the first one between puffs |
| **Pressed pictures for phones** (or a **.zip**) | To match a phone film (the Stage's **Lighter frames for phones**) |

A .zip is read in the order of the names inside it, like the Stage's frames zip.

## Mist

| Option | Notes |
| --- | --- |
| **Nozzle across / down** | Where the mist comes out, in % of the picture (not of the screen). It stays on the nozzle at every screen size, because it follows the picture's "cover" fit |
| **Nozzle on phones** | The same for the phone pictures |
| **Colour** | Default white. A tint (pale blue, pink) suits a coloured liquid |
| **Amount** | How much mist each press makes, 0.2–3, default 1 |
| **Size** | How far the cloud grows towards the visitor, 0.3–2, default 1 |

## Emptying

This part is optional. Without it, the number still counts down.

| Option | Notes |
| --- | --- |
| **Levels (.zip)** | Pictures of one area of the photo (the glass), all the same size, from full to empty, in name order. They are laid over the picture as it empties, blending from one to the next |
| **Area left / top** | Where that area starts, in the **photo's own pixels** (the film's pictures at full size), from the top left |
| **Levels for phones** + **area left / top on phones** | The same for the phone pictures |
| **Last level after** | After how many presses the last level picture is reached. Part of the glass may be hidden behind the metal, so the last picture you can see may come well before the last press: 31 of 90 in the picture above |

To make the levels, render the glass area at each level from the same camera as the film's last picture (or paint
them), crop each to the same rectangle, and note that rectangle's left and top.

## In a Stage

- The button works only while the film shows its last picture. When the film ends on copies of its last picture (to
  rest there for a while), the button works through all of them.
- **Scrolling back:** the glass fills first, and the film waits on its last picture until it is full, then the camera
  leaves. Coming forward again, the glass empties back to where it was. The count is kept.
- The pressed pictures and the levels start loading when the film is half way, after the film's own pictures.

## Build around it

Each press sends **`upw:hold-spray`** from the element, with `used` and `left`:

```js
document.addEventListener('upw:hold-spray', function (e) {
  if (e.detail.left === 0) { document.querySelector('.my-refill-offer').hidden = false; }
});
```

The parts have their own classes, so a page can move them: `.sc-hspray__press` (holds the button), `.sc-hspray__hold`
(the button), `.sc-hspray__count` (the number, line and refill), `.sc-hspray__left` (the number), `.sc-hspray__line`,
`.sc-hspray__again` and `.sc-hspray__shop`. The element has `.is-hs-down` while the button is held, `.is-hs-used` after the
first press and `.is-hs-empty` at zero. Without a Button Preset, inside a Stage scene, the button keeps dark text on its light fill.

## Good to know

- **Keyboard:** Space and Enter press the button while they are held. A click from a screen reader gives one press.
  The number and the line are read out when they change.
- **On phones** the button does not start a scroll or a long-press menu.
- **Less motion:** no mist and no pressed pictures; the number, the line and the glass level still change, at once. In a
  Stage, less motion turns the Stage into plain scenes (see [Scrollytelling](/animation-engine/scrollytelling)), so there
  is no film: the button still counts down.
- **Without JavaScript, in the page builder and in the Live Editor:** the still picture (when there is one) and the
  number show, without the button.
- **Speed:** the mist is drawn only while there is mist, and nothing is drawn while the section is off the screen.
