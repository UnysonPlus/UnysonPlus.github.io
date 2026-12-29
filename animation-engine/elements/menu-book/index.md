---
sidebar_position: 12.998
title: Menu Book
slug: /menu-book
description: Your shop's products as an open menu book. The categories are tabs and each one turns a page; the left page lists the dishes with their weight, price and an Add button that stamps the line, and the right page shows the photo of the dish you point at.
---

# Menu Book

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Menu Book in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

Your shop's products as an open menu book. The categories sit above it as tabs, and choosing one turns the page. The
left page lists that category's dishes: the name, a line about it, its weight and price, and a **+** button. The right
page shows a big photo of the dish the visitor points at, with "Double Heft · 412 g of it" under it. Pressing **+**
puts the dish in the cart and stamps the line **ADDED** like a rubber stamp; a second press makes it "ADDED ×2".

It suits restaurants, takeaways, bakeries and cafés: any shop whose products are read like a menu.

*Needs Animation Engine 1.6.24 and the Shop extension 1.0.8 or later. The products come from **Shop › Products**:
the line under each one is its short description, the weight is its **Weight** field (under Shipping), and the photo is
its featured image.*

*From Menu Book 1.0.4, adding to the cart goes through the Shop's shared cart (`window.fwShopCart`, Shop 1.0.16 or later), so it adds to the cart, updates the cart count and answers the same way as every other selling element. With an older Shop, **+** opens the dish's own page instead. See [For developers](/extensions/shop/developers#adding-to-the-cart-from-your-own-element-windowfwshopcart).*

**See it live:** the [Menu Book demo page](https://demos.unysonplus.com/animation-engine/menu-book/) shows a
four-course menu, a dark book in your own colours, a fading book without the page turn, and a plain one.

<img src="/img/animation-engine/menu-book/examples.webp" alt="Left, a computer view on a dark page: four tabs (Burgers, chosen in red, then Chicken, Sides and Shakes) above an open cream-coloured book. The left page is headed BURGERS and lists Double Heft (two smashed patties, double cheese, pickles, slaw; 412 g, £11.50) with a red ADDED stamp on its line, and Single Smash (238 g, £7.50), each with a black plus button. The right page shows a large photo of a cheeseburger captioned Single Smash, 238 g of it. Right, the same on a phone: the tabs, the list, then the photo of the Double Heft under it." width="930" />

## Add it

Builder palette → **Animation Engine** → **Menu Book**.

1. Put your products in categories in **Shop › Products** (one page per category) and give each one a short
   description, a weight and a photo.
2. In **Menu**, choose the categories, or leave it empty for all of them.
3. In **Book**, set the paper and accent colours to suit the site.

Photos work best **see-through** (a PNG or WebP with no background), so the dish sits on the paper. A product with no
photo keeps the previous photo on the right page.

## Menu

| Option | What it does |
| --- | --- |
| **Categories** | One tab (one page) each, in the order you pick them. Empty = every top-level category that has products, in Shop order (at most 8). The tab shows the category's name; its description, if it has one, is printed under the title. |
| **Products on a page** | At most this many (1 to 12, 6 by default), in your own order from **Shop › Products**. |
| **Open at** | **The first category** or **The last category**. |
| **Category title tag** | h2, h3 (the default), h4 or p, to fit the page's headings. |
| **Line under each product** | Its short description. |
| **Weight** | From the product's Weight field, shown in grams. A product without one shows no weight. |
| **Price** | The price of its first available option. |

## Book

| Option | What it does |
| --- | --- |
| **Turn the page** | A page turns when the tab changes. Off = the pages fade. Phones and visitors who ask for less motion always get the fade. |
| **Paper** | Empty = warm off-white. |
| **Text on the paper** | Empty = near-black. |
| **Accent** | The category titles, the line pointed at and the ADDED stamp. Empty = tomato red. |
| **Chosen tab** | Empty = the accent. |

## Buttons

| Option | What it does |
| --- | --- |
| **Stamp** | Printed across a line once it is in the cart; a second add makes it "ADDED ×2". Empty = "ADDED". Keep it to a word or two: from version 1.0.2 a longer stamp wraps onto two lines. |
| **After adding** | **Stamp the line and bump the header's cart** (the default), or **also open the header's cart** when it can be seen. |
| **Button for products that need choices** | A product whose add-ons must be picked first (a "choose 2 sauces" group) gets a link to its own page instead of **+**. Empty = "Choose". |

A product out of stock is shown faded, with no button. While the shop is not selling online there are no buttons at
all: the book is then a plain menu.

## What visitors see

- **Pointing at a line** (with a mouse) or moving to it with the keyboard brings its photo onto the right page, with
  its name and weight under it. The line's name turns the accent colour.
- **Choosing a tab** turns the page: a leaf swings over from the right, and the new list and photo are under it. With
  the arrow keys, Home and End the tabs work like any tab list.
- **Pressing +** adds one of that dish to the cart. The line is stamped, every Shop cart count on the page goes up and
  the header's cart gives a little bump. If the cart refuses (out of stock since the page loaded), the reason shows
  under the list.
- **On phones** (760 px and narrower) the book is one page: the tabs scroll sideways, then the list, then the photo
  under it. The pages fade instead of turning.

## Build around it

After adding to the cart it sends `fw-shop-cart-added` and `fw-shop-cart-changed` and updates every Shop cart count
(`data-fw-shop-count`), like the Shop's own buttons.

The parts have their own classes: `.sc-mbk__tabs`, `.sc-mbk__tab`, `.sc-mbk__page--l` (the list), `.sc-mbk__panel`
(one category), `.sc-mbk__item` (each line; `.is-current` on the one pointed at), `.sc-mbk__add`, `.sc-mbk__stamp`,
`.sc-mbk__page--r`, `.sc-mbk__photo`, `.sc-mbk__caption`. The colours are CSS variables on `.sc-mbk`:
`--mbk-paper`, `--mbk-ink`, `--mbk-accent` and `--mbk-tab`.

## Good to know

- **Screen readers:** the tabs are a real tab list, each **+** is read as "Add Double Heft to the cart", and each add
  is announced ("Double Heft is in your cart."). The photo page is hidden from screen readers: the list already says it all.
- **Without JavaScript** every category is shown one under the other, so nothing is lost.
- **Less motion:** no page turn and no stamp animation; the pages fade and the stamp just appears.
- **The static preview** of a template (a copy with no WordPress behind it) adds to its preview basket like the
  Shop's own buttons.
- **Speed:** the photos load only when they are needed, at the size the page shows them.
