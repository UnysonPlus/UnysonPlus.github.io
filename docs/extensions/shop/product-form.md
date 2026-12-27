---
sidebar_position: 4.5
title: "Product Form: Fill a Box, Build a Bowl, Order on Any Page"
sidebar_label: "Product Form (fill a box)"
description: "The Unyson+ Shop's Product Form element puts a product's order form on any page: its add-ons as photo cards with plus and minus buttons, size tabs, a live receipt with the total, and a box that fills as the customer picks and closes when it goes in the cart."
keywords: [build a box wordpress, fill a box order form, pick and mix box wordpress, custom box builder, bakery order form wordpress, product configurator wordpress, add-ons order form, woocommerce mix and match alternative]
---

# Product Form: fill a box on any page

The **Product Form** element (shortcode `shop_product_form`) puts a product's order form on any page, not only on
the product's own page. It is made for products the customer puts together: a box of six buns, a bowl with three
toppings, a gift hamper. The product's [add-on groups](./add-ons) become photo cards; the customer picks with
**+** and **−**, watches a receipt add up, and sends the whole thing to the cart with one button.

<img src="/img/extensions/shop/product-form.png" alt="A Product Form: size tabs for boxes of 2, 4 and 6, eight bun cards with counts and extra prices, a box holding five buns, and a receipt with the total" width="1280" />

## What the customer sees

- **Size tabs** when the form holds more than one product (a box of 2, 4 and 6). Each tab shows the size and the
  price. Switching keeps what was already picked, as far as the new size allows.
- **A card for each choice:** its picture, name, a short line about it, the extra price (**+£0.50**), what is
  left ("4 left", "Sold out", "Not today"), and **+** / **−** buttons. A badge counts how many of it are in.
  The **+** stops at what is left and at the group's limit; in a group that takes one choice, picking another
  swaps it.
- **"5 of 6 chosen"** above the receipt, read out to screen readers as it changes.
- **The receipt:** the product and its price, one line per choice ("2 × The Original", "1 × Ube & Cheese +£0.50")
  and the total. Lines appear the moment a card is picked; the prices come from the shop, so included picks and
  stock limits are always right.
- **The box** (for a fixed-size product): a box drawn at three-quarters with one slot per item (2 = 2×1,
  4 = 2×2, 6 = 3×2, 8 = 4×2). Each picked picture flies into the next slot and lands with a small squash. The lid
  stays open while picking.
- **Add box to basket** works once every group has what it needs. The lid then closes (with a band in your
  colour and your name on it), the header's [cart icon](./selling#the-cart-in-the-header) bumps and its small cart
  opens, and the form starts again for the next box.

On a phone the cards are two to a row and the box, the count, the total and the button stay in a strip at the top
while the cards scroll. With "reduce motion" set on the device, nothing flies and the lid simply closes.

## Set it up

1. Make the product and its add-on groups (Shop › Products › the product › **Add-ons**). For a box, use one group
   with **Choose at least** and **At most** both set to the box size and **A choice can be picked more than once** on. Give each choice a picture, or
   link it to the product it draws stock from (its picture and short description are used).
2. For several sizes, make one product per size with the same choices (a box of 2, a box of 4, a box of 6).
3. In the page builder, add **Product Form** (Components tab) and pick the product(s) in the order the tabs
   should show.
4. The shop must be selling (Shop › Settings), and the product must be published with its price shown.

## Settings

| Setting | What it does | Default |
| --- | --- | --- |
| **Products** | One product, or up to eight shown as tabs, in this order | none |
| **Tab open at first** | The first or the last product | The first |
| **Tab text** | The box size and the price, or the product name and the price | Size |
| **Show a line about each choice** | The short description of the product a choice draws its stock from | Yes |
| **Heading tag of a choice name** | H2 to H6 or p, by its place in the page outline | H3 |
| **Button text** | The add button | Add box to basket |
| **Start-again text** | A button that empties the box; leave empty to leave it out | Start again |
| **After adding** | Open the header's small cart (when the header has a Shop Cart and its icon is on screen), or only say it was added | Open |
| **Cards in a row** | 2 to 6 on a wide screen; two on tablets and phones | 4 |
| **Show the box** | The box view, for a product whose first add-on group takes a fixed number (up to 24) | Yes |
| **Lid text** / **Small lid text** | Printed on the lid | The site name / none |
| **Box colour** | The box's card | White |
| **Band colour** | The band across the closed lid (also the lid text's colour) | The primary colour |
| **Show the receipt** | The receipt and its total | Yes |
| **Receipt heading** | Above the lines | The site name |

Plus the usual Styling, Animations and Advanced tabs.

## Starter Sites

A [Starter Site](/extensions/template-library/starter-sites) carries the form with its products: the products
travel by their address, so the form on the new site points at the imported ones (also when an import had to
rename one because the site already had a product at that address).

## Limits

- The form sells a product's **default variant**. Products with options (size, colour) belong on their own product
  page.
- One of each box per click: the quantity is always one. A second box is a second line in the cart.
- The box view shows the **first** repeatable group with a fixed number; other groups appear as cards and in the
  receipt but not in the box.
- The cards follow the theme's colours; the box and band take their own colours from the settings.

## For developers

- Events, bubbling from the element: `fw-shop-addons-change` `{ group, count, max, picks }`,
  `fw-shop-addons-full` `{ group, count }` and `fw-shop-cart-added` `{ line, count, variant, picks }` (the line
  is the cart line's key). It also updates every `[data-fw-shop-count]` and fires `fw-shop-cart-changed` on
  `document`, like the rest of the shop.
- The receipt adds up at once in the browser, from each card's `data-price`, each group's `data-free` (the dearest
  picks are the included ones) and the money format in the wrapper's `data-money`, so the total never lags a pick.
  A moment later it asks `POST /wp-json/fw-shop/v1/cart/price` with `partial: 1`, which prices what is picked so far
  without the "choose at least" check and answers with `receipt` lines, and the server's figures replace the first
  sum. The cart prices the line again when it is added; see [Developers](./developers).
- The shop's styles are kept by the Asset Optimizer's unused-CSS purge on every page that loads them: much of the
  shop's markup (the small cart's lines, the box, the states) is added by its scripts after the page is scanned, so
  the shop registers its `fw-shop` classes with `fw:ext:asset-optimizer:protected_classes`.
- The items in the box stand a little above its floor, so their shadows are not cut off at the tray line. The
  height is the custom property `--fw-shop-pf-lift` (default `12px`; set it on `.fw-shop-pf__box`, or `0` for none),
  applied with the CSS `translate` property. When the lid shuts, the items settle back onto the floor so none shows
  through it. The little squash when an item lands uses the `scale` property alone, so a theme can change an item's
  resting `transform` without a jump.
- The script and styles (`static/js/product-form.js`, `static/css/product-form.css`) load only on pages with the
  element.
