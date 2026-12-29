---
sidebar_position: 12.997
title: Weigh Scale
slug: /weigh-scale
description: Shop products as buttons beside an old kitchen scale. Each tap drops the dish onto the scale, the needle swings to the new weight, the grams and price count up, and one button puts the whole pile in the cart.
---

# Weigh Scale

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Weigh Scale in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

Your shop's products as a row of buttons beside an old enamel kitchen scale. Each tap drops that dish's picture onto
the scale's plate, where the dishes heap up. The scale gives a little thud, the needle swings to the new weight and
settles like a real dial, and the grams and the price count up underneath. One button then puts the whole pile in the
cart.

It suits takeaways and food shops (burgers, cakes, sweets by weight), and any shop where "how much have I got" is
part of the fun.

*Needs Animation Engine 1.6.24 and the Shop extension 1.0.8 or later. The products come from **Shop › Products**:
each one's weight is its **Weight** field (under Shipping), its price is its price and its picture is its featured
image.*

*From Weigh Scale 1.0.4, adding to the cart goes through the Shop's shared cart (`window.fwShopCart`, Shop 1.0.16 or later), so it adds to the cart, updates the cart count and answers the same way as every other selling element. With an older Shop, the scale says it could not add the pile; update the Shop. See [For developers](/extensions/shop/developers#adding-to-the-cart-from-your-own-element-windowfwshopcart).*

**See it live:** the [Weigh Scale demo page](https://demos.unysonplus.com/animation-engine/weigh-scale/) shows a
pizza shop's scale, one in your own colours, a small one, and a counter outside the scale that reads the pile.

<img src="/img/animation-engine/weigh-scale/examples.webp" alt="Left, a computer view on a dark page: eight product buttons (Double Heft 412 g £11.50, Single Smash, Crispy Chicken, Hot-Honey Wings, Fries, Onion Rings, Cheeseburger Pizza Slice, Vanilla Shake), a yellow Add the pile to the cart button, Take the last one off and Clear the scale links, and the line Vanilla Shake is on the scale, 1,042 grams, £20.20 so far. Right of it a red kitchen scale with a burger, fries and a milkshake on its plate, the needle just past 1 on a dial marked 0 to 2.5 kilograms, and under it 1,042 grams and £20.20 so far. Far right, the same on a phone: the buttons first, then the scale, smaller." width="930" />

## Add it

Builder palette → **Animation Engine** → **Weigh Scale**.

1. Give your products a **Weight** in **Shop › Products** (Shipping). The weight unit in **Shop › Settings** can be g,
   kg, lb or oz: the scale turns it into grams.
2. In **Products**, choose which products get a button.
3. In **Scale**, set the top of the dial and the scale's colour.

Pictures work best **see-through** (a PNG or WebP with no background), so the dishes heap up instead of stacking
boxes. Heavier dishes are drawn bigger.

## Products

| Option | What it does |
| --- | --- |
| **Show** | **All products**, **Products in these categories** or **These products** (in the order you pick them). |
| **Categories** | For "Products in these categories". |
| **Products** | For "These products". |
| **How many** | At most this many buttons (1 to 16). |
| **Order** | Your own order then newest, name, or price (lowest or highest first). |
| **Products with no weight** | **Leave them out** (the default) or **Show them, weighing 0 g**. In the page builder, a note names the products left out, so you can give them a weight. |

A product whose add-ons must be chosen first (a "choose 2 sauces" group) is left out too, and named in the same
note: it needs its own page or the [Product Form](/extensions/shop/product-form). A product with options (size, colour) adds
its first available variant. A product out of stock keeps its button, switched off.

## Scale

| Option | What it does |
| --- | --- |
| **Top of the dial** | In grams, 500 to 10,000 (2,500 by default). The dial is marked in five steps up to it: in kilograms from 1,000 g up, otherwise in grams. The needle stops at the top; the readout keeps counting. |
| **Scale colour** | The scale's body and needle. Empty = tomato red. A darker shade of it rims the dial. |
| **Name on the dial** | Printed in capitals on the dial. Empty = the site name. Keep it short. |
| **Prices** | The price on each button and the running total under the scale. Off = grams only. |

## Buttons

| Option | What it does |
| --- | --- |
| **Add button** | Empty = "Add the pile to the cart". It is not shown while the shop is not selling online. |
| **After adding** | **Stay on the page**: the scale empties, "The pile is in your cart. View cart" shows, and the header's Shop Cart opens when it can be seen. **Go to the cart page**: straight to the cart. |
| **Take-one-off button** | Empty = "Take the last one off". A single dash (`-`) hides it. |
| **Clear button** | Empty = "Clear the scale". A single dash (`-`) hides it. |
| **Text on the empty scale** | Empty = "The scale is waiting." |

## What visitors see

- **A tap on a product** drops its picture onto the plate (the newest one falls from above). When it lands the scale
  thuds, the needle swings to the new total and overshoots by a few percent before it settles, and the grams and price
  count up.
- **The heap:** the dishes sit in rows, the widest row at the bottom, each row above a little narrower. The last nine
  pictures are drawn. The space above the plate starts small, so the empty scale sits close to what is above it, and
  grows with the heap; when the scale is beside the buttons, the page scrolls with it, so the scale and the buttons stay
  where they are while you tap. A heap taller than its full space shrinks to fit. A product with no picture still adds
  its weight and price, and its button shows just its name, weight and price.
- **Add the pile to the cart** adds every product on the scale, each with how many of it are there. The cart works out
  the real price (sales, add-on prices and so on): the running total is only the sum of the prices on the buttons. If
  something cannot be added, what did go in comes off the scale and the reason shows under the buttons.

## Build around it

Each change sends the event **`upw-weigh-change`** on the document, with `grams`, `total`, `count` and `items` (the
variant ids on the scale). Anything on the page marked `data-upw-weigh-grams`, `data-upw-weigh-total` or
`data-upw-weigh-count` is kept up to date too, so a header can carry a little "your pile" counter:

```html
<a href="#scale">Your pile <span data-upw-weigh-grams>0 g</span> <span data-upw-weigh-total>£0.00</span></a>
```

After adding to the cart it also sends `fw-shop-cart-added` and updates every Shop cart count (`data-fw-shop-count`),
like the Shop's own buttons.

The parts have their own classes: `.sc-wsc__picker`, `.sc-wsc__pick` (each button), `.sc-wsc__tools`, `.sc-wsc__add`,
`.sc-wsc__undo`, `.sc-wsc__clear`, `.sc-wsc__result`, `.sc-wsc__pile`, `.sc-wsc__scale`, `.sc-wsc__readout`. The
colours are CSS variables on `.sc-wsc`: `--wsc-body` (the scale), `--wsc-dark` (the dial's rim), `--wsc-face` (the
dial) and `--wsc-ink` (its marks). The buttons take their colours from the text around them, so they suit a dark or a
light section.

## Good to know

- **Screen readers:** each button is read as "Add Double Heft, 412 g, £11.50", and each change is announced ("Fries
  is on the scale. 592 grams, £15.30 so far."). The moving numbers are hidden from screen readers so they do not chatter.
- **Layout:** when the element is 820 px wide or more, the buttons sit beside the scale, level with its body, so the
  needle stays in view while tapping. Narrower (a phone, or a narrow column) the scale sits under the buttons. On phones
  (760 px and narrower) the scale is about 280 px wide.
- **Less motion:** nothing falls or thuds; the needle and the numbers jump straight to the new weight.
- **The static preview** of a template (a copy with no WordPress behind it) adds to its preview basket like the
  Shop's own buttons.
- **Speed:** nothing runs until a button is pressed; the dish pictures load only when they land.
