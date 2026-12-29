---
sidebar_position: 12.98
title: Product Arc
slug: /product-arc
description: Shop products on a big turning board - the middle one large, the others smaller along an arc. Visitors turn it with the arrows, a drag or the keys, pick the options and add the middle product to the cart.
---

# Product Arc

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Product Arc in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

Your shop's products on a big turning board. The middle product is shown large, and the others get smaller as they go
down an arc to each side. Visitors turn the board with the arrows, a drag, the arrow keys or a click on a side item.
The panel under it shows the middle product's name, its option buttons (size, colour…) and the price for those options,
with **Add to cart**. The picture can then fly into the cart in your header.

It suits a menu (pizzas, cakes, bowls), a small range seen from above (plates, records, watch faces), and any shop
where a few products deserve the whole screen.

*Needs Animation Engine 1.6.24 and the Shop extension 1.0.1 or later. The products come from **Shop › Products**.*

*From Product Arc 1.0.5, adding to the cart goes through the Shop's shared cart (`window.fwShopCart`, Shop 1.0.16 or later), so it adds to the cart, updates the cart count and answers the same way as every other selling element. With an older Shop, the panel shows **See the product** instead of the add button. See [For developers](/extensions/shop/developers#adding-to-the-cart-from-your-own-element-windowfwshopcart).*

<img src="/img/animation-engine/product-arc/examples.webp" alt="Left, a computer view: a large Margherita pizza in the middle, two smaller pizzas on each side going down a faint arc, round arrow buttons, the name Margherita, a line of description, size buttons 10, 12 and 14 inch with 12 inch chosen, the price $11.00 and an Add to cart button. Right, the same board on a phone: one pizza on each side, the name between the arrows, the description, the size buttons, $9.00 and Add to cart." width="930" />

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/product-arc/)**.

## Add it

Builder palette → **Animation Engine** → **Product Arc**.

1. In **Products**, choose which products to show (featured ones by default).
2. In **Board**, set the size and the curve, and whether the items roll.
3. In **Panel**, choose what shows under the board.

Pictures work best **see-through and seen from above** (a PNG or WebP with no background), all about the same size.

## Products

| Option | What it does |
| --- | --- |
| **Show** | **Featured products**, **Products in these categories**, **These products** (in the order you pick them) or **All products**. The board follows your edits in Shop › Products. |
| **Categories** | For "Products in these categories". |
| **Products** | For "These products". |
| **How many** | At most this many on the board (3 to 24). |
| **Order** | Your own order then newest, newest first, name, or price (lowest or highest first). |
| **Leave out what is out of stock** | Off by default: an out-of-stock product stays on the board with its button switched off. |
| **In the middle first** | The middle product of the list, or the first one. |

## Board

| Option | What it does |
| --- | --- |
| **Middle item size** | In px, on a computer. On a narrow screen it shrinks so the side items still fit. |
| **Middle item size on phones** | In px. It shrinks too if a side item would not fit whole. |
| **Size of the items beside it** | In % of the middle one. |
| **Curve** | How far the items drop towards the sides. 0 = a nearly straight row. |
| **Items on each side** | For computers, tablets and phones separately. An item that would not fit whole is left out rather than cut off. |
| **Roll the items** | Each item turns slowly and rolls as the board turns. Good for round things seen from above; switch it off for bottles, shoes and other upright things. |
| **Show the circle** | A faint line along the circle the items travel on. |
| **Shadow under each item** | A soft shadow under each picture. |
| **Opening** | Played once, when the board first comes into view. **A ball pops in, the items burst out of it in a ring, then swing into the arc**, **The items rise into place one after the other**, or **None**. |
| **Ball colour** | For the first opening. Empty = a dough colour. |

## Panel

| Option | What it does |
| --- | --- |
| **Product name tag** | h2, h3, h4 or p. The name links to the product's page. |
| **Short description** | The product's short description. |
| **Option buttons** | One row of buttons per option (size, colour…), made from the product's variants. A colour option shows swatches. |
| **Price** | The price of the chosen options, worked out by the Shop exactly as on the product's page (sale prices, prices hidden from guests and so on). |
| **Button words** | Empty = "Add to cart". When the shop is not selling online yet, the button is **See it** and opens the product's page. |
| **The picture flies to the cart** | After adding, the picture flies into the cart count in your header: anything marked `data-fw-shop-count`, like the Shop's cart link `[shop_cart_link]`. The count goes up and a "View cart" link appears under the button. |
| **Previous / Next button, for screen readers** | Empty = "Previous product" / "Next product". |

## Build around it

When the middle product changes, the element sends the event **`upw:product-arc-change`**, with the product's `index`,
`id`, `name` and `url`, so the rest of the page can follow it:

```js
document.addEventListener('upw:product-arc-change', function (e) {
  document.querySelector('.my-caption').textContent = 'Now showing: ' + e.detail.name;
});
```

The parts have their own classes: `.sc-parc__board` (the board), `.sc-parc__item` (each product; the middle one also has
`.is-current`), `.sc-parc__panel`, `.sc-parc__name`, `.sc-parc__text`, `.sc-parc__options`, `.sc-parc__choice`,
`.sc-parc__price`, `.sc-parc__add` and `.sc-parc__result`. On a dark section, set the colours of the chosen option button
with `--parc-pick` (its background) and `--parc-pick-text` (its words):

```css
.my-dark-band .sc-parc { --parc-pick: #f4efe6; --parc-pick-text: #15110d; }
```

## Good to know

- **Keyboard:** the board can take focus; the left and right arrow keys turn it, and the option buttons and Add to cart
  are ordinary controls. The panel is read out when the product changes.
- **On phones** a sideways drag turns the board and an up-and-down swipe still scrolls the page.
- **Wide or narrow:** with room, the panel sits between the side items; otherwise it goes under the board.
- **Less motion:** no opening and no rolling; the board jumps to the next product instead of turning.
- **Without JavaScript, in the page builder and in the Live Editor** the products show as a row of linked pictures with
  the first product's details under them.
- **Speed:** the pictures are ordinary pictures; the slow turning (with **Roll the items**) runs only while the board is on the screen, and nothing runs at all when rolling is off and the board is still.
