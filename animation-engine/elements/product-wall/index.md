---
sidebar_position: 12.986
title: Product Wall
slug: /product-wall
description: A wall of product pictures from the Shop. A click flies one product up close, and a panel beside it shows its name, price, description, sizes and Add to cart. The arrows move between products without going back to the wall.
---

# Product Wall

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Product Wall in the **Animation Engine**
group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A first screen for a shop whose products are best seen whole: a wall of large pictures, one tile per product, each with
its name and price. When a visitor clicks a tile, that product's big picture grows out of the tile and flies to one side
of the screen, while the wall around it closes away. Then a panel fades in on the other side with the product's kind,
name, price, short description, its options (sizes, colours) and **Add to cart**. The arrows go to the next or previous
product without leaving: the picture crossfades and the panel swaps. **Back** flies the product home to its tile.

It suits products that look good large and alike: helmets, watches, bags, shoes, guitars, chairs, bottles, prints. It
reads its products from the [Shop](/extensions/shop), so the wall follows when you change a product, a price or the
stock there.

*Needs Animation Engine 1.6.24 or later and the Shop 1.0.1 or later.*

*From Product Wall 1.0.4, adding to the cart goes through the Shop's shared cart (`window.fwShopCart`, Shop 1.0.16 or later), so it adds to the cart, updates the cart count and answers the same way as every other selling element. With an older Shop, the panel shows **See the product** instead of the add button. See [For developers](/extensions/shop/developers#adding-to-the-cart-from-your-own-element-windowfwshopcart).*

**See it live:** the [Product Wall demo page](https://demos.unysonplus.com/animation-engine/product-wall/) shows a
wall of glass vessels, one with a boxed panel, one where a small icon flies to the cart, tiles named on hover, and a
smaller wall of two columns.

<img src="/img/animation-engine/product-wall/wall.webp" alt="A wall of six motorcycle helmets, three across and two down, each on a lit plinth in front of dark marble, with its name and price under it. A large word, Halvane, sits in the middle of the wall and a small line, Pick a helmet, at the bottom." width="620" />

## Add it

Builder palette → **Animation Engine** → **Product Wall**.

1. Put it at the top of the page, in a **full-width** section (or flexbox) with **no padding**, so the wall fills the
   screen.
2. In **Products**, choose what it shows: your featured products, the products in some categories, the products you
   pick (in your order), or all of them.
3. Give every product two pictures in **Shop → Products**: its product picture for the wall, and a large version of the
   same view (2000 px wide or more) as the first picture of its gallery. Then set **Picture up close** to **The first
   picture of its gallery**.

**The pictures make it.** Take every product the same way: the same background, light, angle and framing. Then the wall
reads as one set and the flight lands without a jump. A wide picture (16:9 or wider) suits the screen up close; leave
room on the side where the panel goes (on the right, by default). The picture grows a little where it must, so it
always reaches both edges of the screen with no strip beside it.

## Products

| Option | What it does |
| --- | --- |
| **Show** | **Featured products** (the default), **Products in these categories**, **These products** (in the order you pick them) or **All products**. |
| **Categories** and **Products** | Used by the two choices above. |
| **How many** | At most this many on the wall (6). Six fill three columns and two rows. |
| **Order** | Your own order then newest, newest first, name, or price either way. |
| **Picture on the wall** | The product's picture, or the first picture of its gallery. |
| **Picture up close** | The product's picture, or the first or second picture of its gallery. A product without that gallery picture uses its own picture. |

Each tile is a link to the product's page, so the wall still works without JavaScript, and a click with Ctrl or Cmd
still opens the product's page in a new tab.

## Wall

| Option | What it does |
| --- | --- |
| **Columns** and **Columns on phones** | 3 and 2. |
| **Height** | **The height of the screen** (the tiles share it; at least 560 px), or **Each tile 16:9**. |
| **Seams** and **Seam colour** | The gap between the tiles, in px (3), and its colour (near black). The same colour is the background behind the picture up close. |
| **Focal point** | The part of each picture that stays in view when a tile crops it, such as `50% 60%`. Empty = the middle. |
| **Name and price on each tile** | **Always**, **On hover** (always shown on touch screens) or **None**. |
| **Dim the others on hover** | The other tiles darken while the pointer is over one. |
| **Words over the wall** and **Mark beside the words** | Optional: your name or a short headline, with an optional logo, in the middle of the wall. **The words are** an H1 (the default), an H2 or plain text. They are hidden on phones, where the header carries the name; screen readers still read them. |
| **Hint under the wall** | Optional small line at the bottom, such as "Click a helmet to see it up close". |

A tile's name and price that would sit under the words or the hint is hidden until the visitor hovers or focuses that
tile, so the two never collide.

## Up close

<img src="/img/animation-engine/product-wall/stage.webp" alt="One helmet up close: the green helmet on its plinth fills the left two thirds of the screen, and on the right a panel reads Retro, full face, Paddock Green, $380.00, three lines of description, a row of size buttons XS to XL with M chosen, an Add to cart button and a Full details link. Back to the wall, 03 / 06 and two arrows run along the bottom." width="620" />

| Option | What it does |
| --- | --- |
| **Where the product sits** | Across the screen, in % (33). The panel takes the other side: past 50, the product sits right and the panel moves to the left. |
| **Up or down** | In % from the top (50). |
| **Zoom** | In % of a picture that just covers the screen (106). |
| **Zoom on phones** | On phones the picture fills the top of the screen and the panel sits under it (80). |
| **Small line above the name** | The product's first category, or none. |
| **The name is** | H2 (the default), H3 or plain text. |
| **Short description** | The product's short description, one line per line you typed. |
| **Link to the product's page** | Its words, such as "Full details". Empty = no link. |
| **Button words** | Empty = "Add to cart". While the shop is not selling online (or a product hides its price) the button becomes **See it**, which opens the product's page. A size that is sold out shows its stock words and cannot be added. |
| **Button style** | From **Theme Settings → General → Buttons**, so it matches the site's other buttons. |
| **Back words** and **Counter** | "Back to the wall", and "01 / 06" between it and the arrows. |
| **Cover the header** | **No** (the default) keeps the site's header, and its cart, on top: the picture opens under a header that stays on screen, or below one that scrolls with the page. **Yes** covers the whole screen. |
| **Panel background** | Empty = the words sit on a dark shade over the picture. A colour puts them in a box of that colour. |
| **Text colour** and **Accent** | Near white, and the price, the small line above the name and the focus ring (empty = the theme's primary colour). |

<img src="/img/animation-engine/product-wall/boxed.webp" alt="The blue helmet up close, with the panel in a dark box on the right: Track, full face, Cobalt Sprint, $520.00 in gold, the description, sizes XS to XL and Add to cart." width="620" />

*With a panel background and a gold accent.*

The options come from the Shop product: each option shows as a row of buttons, or as round swatches for a colour option
set to swatches. Choosing one shows the price of that variant (the Shop's own price, sale price included).

## Motion

| Option | What it does |
| --- | --- |
| **Flight time** | In milliseconds (1100). Going back takes a little less. |
| **Entrance** | The tiles light up from 10% as the wall comes into view (never from nothing, so the first paint already shows them). |
| **When it goes in the cart** | **The picture flies to the header's cart** (the default), **My own picture pops up and rides to the cart**, or **Nothing flies; the count changes**. Either way the cart count updates and bumps. |
| **Its picture** | For the second choice: a small line drawing that belongs with what you sell (a motorbike for helmets, a bike, a paper plane), SVG or PNG. It pops up from the button, leans back and rides to the cart. |

## On phones

<img src="/img/animation-engine/product-wall/phone.webp" alt="A helmet up close on a phone: the black helmet with a gold visor at the top, then Road, full face, Nocturne Carbon, $640.00, the description, the size buttons, a wide Add to cart button and a Full details link, with Back to the wall and the two arrows at the bottom." width="200" />

The wall becomes two columns. Up close, the picture fills the top of the screen and the panel sits under it on a shade;
the counter is left out to make room.

## Good to know

- **Keyboard:** every tile is a link, reached with Tab. Up close the panel is a dialog: the focus moves to **Back** and
  stays inside until it closes, the left and right keys change product (except inside a row of sizes, where they choose
  a size), and **Esc** closes it and puts the focus back on that product's tile.
- **Less motion:** when someone has asked for less motion nothing flies or fades: the picture and the panel just appear,
  and nothing flies to the cart.
- **Speed:** the wall is plain HTML with responsive images, the first row loaded first; a big picture is loaded only when
  its product opens. The element adds about 15 KB of script and 12 KB of CSS.
- **In the page builder and in the Live Editor** the wall shows, standing still, and a click does not open a product.
- **The Shop:** adding goes through the Shop the same way as [Product Arc](/animation-engine/product-arc) and
  [Product Stage](/animation-engine/product-stage). Every cart count on the page updates, the document gets a
  `fw-shop-cart-changed` event and the element a `fw-shop-cart-added` event.
- The parts have their own classes for restyling: `.sc-pwall__tile`, `.sc-pwall__tag`, `.sc-pwall__mark`,
  `.sc-pwall__hint`, `.sc-pwall__stage`, `.sc-pwall__panel`, `.sc-pwall__kind`, `.sc-pwall__name`, `.sc-pwall__price`,
  `.sc-pwall__spec`, `.sc-pwall__choice`, `.sc-pwall__add`, `.sc-pwall__nav`.
