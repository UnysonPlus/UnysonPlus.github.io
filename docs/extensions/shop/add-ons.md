---
sidebar_position: 2.5
title: "Product Add-ons: Extras, Toppings and Build-a-Box"
sidebar_label: "Add-ons"
description: "How to add extras to a product in the Unyson+ Shop: groups of toppings, sides or flavours with their own rule (choose exactly 6, up to 4, at least 1), extras included in the price, choices picked more than once, stock drawn from another product, and one cart line with everything listed."
keywords: [wordpress product add-ons, product extras, build your own box, burrito bowl toppings, pick and mix box, product customisation wordpress, extra options price, choose 6 flavours]
---

# Add-ons

Add-ons are extras a customer picks **with** a product: toppings for a bowl, sides with a meal, flavours for a
box of six, engraving on a gift. Whatever they pick goes into the cart as **one line**, with the picks listed
under the product's name and their prices added to it.

They are not the same as [options and variants](./products#prices-and-variants). Use an **option** when each
choice is a different item you stock and price on its own (a mug in red or blue, a shirt in S, M or L). Use an
**add-on group** when the customer builds one item from parts: one bowl, any toppings.

<img src="/img/extensions/shop/add-ons-bowl.png" alt="A product page with a Base group of two radio choices, a Toppings group of tick boxes with prices and one marked Not today, a count of 3 of 4 chosen, and the total" width="645" />

## Add a group

Open a product and go to the **Add-ons** tab. Click **Add a group** and fill in:

| Field | What it does |
| --- | --- |
| **Group name** | Shown above the choices: *Base*, *Toppings*, *Your buns*. |
| **Choose at least** | How many the customer must pick. `0` makes the group optional. |
| **At most** | The most they may pick. `0` means no limit. Set it equal to *Choose at least* for "choose exactly 6". |
| **Included in the price** | How many picks cost nothing. "The first 2 toppings are included." |
| **A choice can be picked more than once** | For a box of six: 2 Classic, 3 Cocoa, 1 Matcha. Each choice gets a counter instead of a tick box. |

<img src="/img/extensions/shop/editor-add-ons.png" alt="The Add-ons tab of the product editor with a Base group and a Toppings group, each with a table of choices: name, extra price, picture, stock from and Not today" width="1334" />

Then add its choices:

| Field | What it does |
| --- | --- |
| **Choice** | Its name. |
| **Extra price** | Added to the product's price for each one picked. Leave it empty for no extra. |
| **Picture** | Optional. Shown on the choice. |
| **Cut-out** | Optional. A see-through picture of the choice alone (a PNG or WebP with no background), for elements that draw the picks onto a picture of the product, such as a bowl that fills. Where there is none they use the **Picture**. The product page and the Product Form show the Picture. |
| **Stock from** | Optional. Takes its stock from another product's variant (see below). |
| **Not today** | Shows the choice as *Not today* and stops anyone picking it, without removing it. |

Change the order of the groups with **Move up**. **Update** the product to save.

## What the customer sees

How a group looks follows its rule:

- **Exactly one** (*At most* 1): a radio list. When the group is optional it starts on *None*.
- **Several**: tick boxes. Once the group is full the rest switch off until one is unticked.
- **Picked more than once**: cards with **−** and **+** and a count such as **4 of 6 chosen**.

Under the groups, a **Total** shows the price with everything picked, worked out by the shop as the customer
picks. **Add to cart stays off until every group's rule is met.**

<img src="/img/extensions/shop/add-ons-box.png" alt="A Your buns group with three cards: Classic at 2, Cocoa marked Sold out, Matcha at 2 with +$0.50, a count of 4 of 6 chosen, and Add to cart still off" width="645" />

In the **cart, checkout, order page, emails and Shop → Orders** the picks are listed under the product's name,
with any extra price:

> **Box of 6**
> **Your buns:** 3 × Classic, 3 × Matcha (+$1.50)

The same product with the same picks is one line; a second bowl with different toppings is a line of its own.

To put the same choices on another page, as photo cards with a live receipt and a box that fills as they are
picked, use the [Product Form](./product-form) element.

## Included picks

*Included in the price* counts picks, and **the dearest picks are the included ones**, so the customer always
gets the better deal. With two toppings included, Salsa (+0.80), Guacamole (+1.50) and Corn (+0.60) add
**0.60**: Guacamole and Salsa are included, Corn is charged.

## Stock from another product

A box of six is usually made from the same buns you sell one at a time. Set each flavour's **Stock from** to
that bun's product and the box draws on its stock:

- a flavour that has run out shows **Sold out** and cannot be picked;
- **+** stops at what is left, and the cart says "Only 3 Classic are left." when there are not enough;
- while the customer pays, the buns are set aside like any other item; once paid, they come off the single
  bun's stock (a box with 2 Classic takes 2 Classic). A cancelled order puts them back.

The list shows the variants of every product that **counts its stock** (Stock tab). A choice without *Stock
from* has no limit.

## Import / Export

Add-ons travel in the **Shop file (JSON)** of [Import / Export](./import-export): the groups, choices, prices,
pictures and cut-outs (by address) and *Not today*. A *Stock from* link is written as the other product's handle and the
variant's SKU (or its options), so it finds the same bun on the new site, wherever the bun is in the file. The
spreadsheet (CSV) does not carry add-ons.

## Good to know

- **Prices always come from the shop.** The page sends only what was picked; the line is priced again in the
  cart and at checkout, so a changed price or a choice switched to *Not today* is caught before payment.
- **Changing a group** (removing it, or a choice) takes an old cart line out with a note to choose again.
- **Up to 12 groups per product and 40 choices per group.**
- A product with add-ons is bought from its own page. The Products element's cards link to it.

## For designers

The picker is plain HTML with these classes, so a theme can restyle it: `.fw-shop-addons`,
`.fw-shop-addon-group` (with `--radio`, `--checkbox` or `--count`, and `is-full` when it is full),
`.fw-shop-addon` (with `has-img`, `is-out`, `is-picked`), `.fw-shop-addons__total`, and
`.fw-shop-addons-list` for the picks under a cart line. It follows the theme's Primary colour.

When a group fills, the page fires a `fw-shop-addons-full` event (it bubbles, with
`detail: { group, count }`), for a small celebration or to scroll to the button:

```js
document.addEventListener( 'fw-shop-addons-full', function ( e ) {
	console.log( 'Full:', e.detail.group, e.detail.count );
} );
```

For code (the REST API, reading picks on an order): [For developers → Add-ons](./developers#add-ons).
