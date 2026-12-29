---
sidebar_position: 12.985
title: Product Stage
slug: /product-stage
description: A first screen for a product line. One big cut-out product on a stage, a huge faint word sliding behind it and a pick for each product; picking one swaps the product, the colour, the word, the words and the garnish around it. Works with the Shop.
---

# Product Stage

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Product Stage in the **Animation Engine**
group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A first screen for a shop with a few products to show off: one big cut-out product stands in the middle, lit by a glow
in its own colour, with a huge faint word sliding slowly behind it and small cut-outs of what it is made of floating
round it. A pick for each product sits beside it. Choosing one swaps five things together: the product tips out one way
and the next swings in from the other, the glow changes colour, the word behind changes, the name, words and price blur
out and back, and the garnish flies out and a new set flies in. Until the visitor picks one, it moves on by itself every
few seconds.

It works for any product line: juices, perfume, sneakers, candles, ice cream, coffee bags, cosmetics. With the
[Shop](/extensions/shop) the button adds the product to the cart, and its picture flies into the header's cart.

*Needs Animation Engine 1.6.24 or later. The Shop is optional.*

*From Product Stage 1.0.3, adding to the cart goes through the Shop's shared cart (`window.fwShopCart`, Shop 1.0.16 or later), so it adds to the cart, updates the cart count and answers the same way as every other selling element. With an older Shop, the button opens the product's page instead. See [For developers](/extensions/shop/developers#adding-to-the-cart-from-your-own-element-windowfwshopcart).*

<img src="/img/animation-engine/product-stage/hero.webp" alt="A bottle of orange juice with a blank cream label printed Pulpwright, No. 1, standing in an orange glow on a dark background. Orange slices, a carrot slice and leaves float round it, the words Blood Orange faintly slide behind it, the name Blood Orange and Carrot with its text, $4.80 and an Add to order button on the left, and four picks with a small bottle each on the right." width="620" />

**See it live:** the [Product Stage demo page](https://demos.unysonplus.com/animation-engine/product-stage/) shows
[the default stage](https://demos.unysonplus.com/animation-engine/product-stage/#ps-default), [a light one with the words on the left](https://demos.unysonplus.com/animation-engine/product-stage/#ps-light),
[the picks under the words](https://demos.unysonplus.com/animation-engine/product-stage/#ps-under), [the accent colour carried to a button](https://demos.unysonplus.com/animation-engine/product-stage/#ps-accent),
[four Shop products picked by SKU](https://demos.unysonplus.com/animation-engine/product-stage/#ps-shop) and [how it looks on phones](https://demos.unysonplus.com/animation-engine/product-stage/#ps-phones).

## Add it

Builder palette → **Animation Engine** → **Product Stage**.

1. Put it at the top of the page, in a **full-width** section (or flexbox) with **no padding**, so it fills the screen.
2. In **Products**, add one product for each pick (two to six read best). Give each its cut-out **Product picture**,
   its **Name**, **Text**, **Colour** and up to four **Garnish** cut-outs.
3. To sell through the Shop, put the SKU of the size to sell in **Shop product**. The price and the button come from
   the Shop.

**The pictures make it.** Use cut-outs on a transparent background (PNG or WebP): every product the same way up, the same
framing and about the same size in its picture, so the swap reads as one product changing. The garnish works best as
small cut-outs seen from above or at an angle (a fruit slice, a leaf, a flower, a coffee bean, a sprinkle of salt).

## Products

Each product has:

| Option | What it does |
| --- | --- |
| **Product picture** | The product alone, cut out on a transparent background. The first product's picture is an ordinary image loaded first (high priority, never lazy), so it can be the page's largest paint. |
| **Alt text** | Empty = its alt text from the Media Library, else the name. |
| **Shop product** | Optional. The **SKU** of the variant to sell (a size, a colour), or the product's id. A SKU still finds it after the page is imported into another site, where every id changes. The button then adds it to the cart, and the Shop's price shows when **Price** is empty. |
| **Overline** | The small line above the name, with a dot in the product's colour. Empty = the one for every product. |
| **Name** and **Second line of the name** | The name, and an optional second line in italic under it ("& Carrot"). |
| **Pick words** and **Pick note** | On its pick. Empty = the name, and the price. |
| **Text** | A line or two about it. |
| **Price** | As it should read ("£4.80"). Empty = the Shop product's price (its sale price too), or none. |
| **Button words** and **Button link** | Empty words = "Add to cart" for a Shop product that can be bought, "See it" for one that cannot (it opens the product's page), else no button. A link of its own wins over the cart. |
| **Colour** and **Deep colour** | The glow behind the product, its pick and the dot. Take the colour from the product (the juice, the bottle, the box). The deep colour is the glow's dark edge; empty = made from the colour. |
| **Word behind it** | The huge faint word that slides behind the product. Empty = the name. |
| **Garnish 1-4** | Small cut-outs that float round the product. Each is used in two of the eight places. |

For every product:

| Option | What it does |
| --- | --- |
| **Overline** | Above every product's name unless the product has its own. |
| **The name is** | **H1** (the default: the stage holds the page's main heading), H2, H3 or plain text. |
| **Link under the words** | Optional, the same for every product ("See all juices"). |
| **What the picks are called** | For screen readers: the picks are a set of tabs with this name ("Choose a juice"). |

## Layout

| Option | What it does |
| --- | --- |
| **Picks** | **Words left, product in the middle, picks right** (the default); **Picks left, product in the middle, words right**; or **Words left, product right, picks in a row under them**. |
| **Height** | **The height of the screen** (640 to 1000 px), or **As tall as it needs**. |
| **Room at the top** | In px (100), for a header that floats over the page. |
| **Product size** | Its height in % of the screen's height (76), up to 700 px. |
| **Words on the product** | Optional: a name printed over a blank label on every product picture (your brand), with "No. 1, No. 2…" under it. **Where the label is** sets its middle, in % from the top of the picture. For a product shot with a blank label, so one photo serves every flavour. |
| **Counter** | "01 / 04" in the bottom corner. |
| **Button style** and **size** | From **Theme Settings → General → Buttons**. Empty = the stage's own: a light pill that takes the product's colour on hover. |

<img src="/img/animation-engine/product-stage/under-light.webp" alt="The same stage on a light cream background with dark text: the words on the left with four picks in two rows under them, and the green juice bottle on the right in a soft green glow, with kale and cucumber floating round it." width="620" />

*Picks in a row under the words, on a light background.*

## Motion

| Option | What it does |
| --- | --- |
| **Next product every** | Seconds (7). 0 = only when a pick is chosen. A bar fills on the chosen pick. It stops for good once the visitor picks one, and waits while the stage is off screen or the tab is hidden. |
| **Garnish** | **Eight round the product**, **Four, a lighter touch**, **My own places**, or **None**. |
| **My own places** | One per line, up to eight: `across, down, size, garnish, depth, front, blur`, in product heights from its middle. For example `-0.44, -0.30, 0.21, 1, 0.9` is garnish 1, up and to the left, a fifth of the product's height, following the pointer strongly. **Front** 1 puts it in front of the product; **blur** 1 makes it soft, as if far away. |
| **Garnish size** | In % (100). |
| **Garnish follows the pointer** | Each piece moves with the pointer by its depth, and the product leans a little. |
| **Garnish floats** | A slow bob and turn. |
| **Word behind the product** | On or off, **how fast it slides** (seconds for one pass; 0 = still) and its font: the name's font in italic, a serif in italic, or the name's font upright. |
| **The page takes the product's colour** | Sets `--stage-tint` and `--stage-tint-deep` on the page and changes them with each pick, so headings, links and buttons elsewhere can follow the chosen product: use `var(--stage-tint)` in Custom CSS or a preset. |
| **Entrance** | The words, the product and the picks rise in as the page opens, from 10% opacity (never from nothing, so the first paint already shows them). |

The garnish is kept clear of the words and the picks in every layout: a piece that would land on them, allowing for its float and the pointer drift, moves out of the way by the shortest route, and one with no room left is not shown (Product Stage 1.0.2 or later).

## Colours

| Option | What it does |
| --- | --- |
| **Background** | Behind the glow (near black). A dark one makes the product shine; a light one works too, with dark text. |
| **Text** | The name, words, picks and the faint word (cream). |
| **Glow strength** | In % (55). |
| **How faint the word is** | In % (7.5): 7 is a whisper, 20 is plain to see. |

## On phones

<img src="/img/animation-engine/product-stage/phone.webp" alt="The stage on a phone: the green juice bottle at the top in a green glow with kale floating beside it, a row of four small picks under it, then the words." width="200" />

On a phone the product comes first, then a row of picks, then the words; the garnish is smaller. Tapping a pick swaps,
and auto-advance runs the same way.

## Good to know

- **Speed:** the first product is drawn by the page itself (picture, words, glow and word), so nothing waits for the
  script; the other products' pictures load once the page has. The element adds about 11 KB of script and 12 KB of CSS.
  Nothing is drawn on a canvas.
- **Keyboard:** the picks are tabs. Tab reaches the chosen one, the arrow keys move between them, Home and End go to the
  first and last. The words are announced when they change.
- **Less motion:** when someone has asked for less motion the swap is instant, nothing floats or drifts, the word stands
  still and there is no auto-advance.
- **Without JavaScript, in the page builder and in the Live Editor** the first product shows, standing still.
- **The Shop:** the button sends the product to the cart through the Shop (the same way [Product Arc](/animation-engine/product-arc)
  does), every cart count on the page updates, and the page gets a `fw-shop-cart-added` event.

- The parts have their own classes for restyling: `.sc-pst__glow`, `.sc-pst__word`, `.sc-pst__copy`, `.sc-pst__name`,
  `.sc-pst__price`, `.sc-pst__btn`, `.sc-pst__prod`, `.sc-pst__label`, `.sc-pst__gar` (each garnish), `.sc-pst__pick`,
  `.sc-pst__count`.
