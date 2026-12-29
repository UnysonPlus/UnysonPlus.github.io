---
sidebar_position: 12.9998
title: Book Shelf
slug: /book-shelf
description: A bookcase of your Shop products, one shelf per category. Each book stands turned so its cover and spine show; + pulls it off the shelf, opens it to its first line and drops it on a pile that is your cart.
---

# Book Shelf

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Book Shelf in the **Animation Engine** group.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A full-width bookcase for a bookshop. Each shelf is one Shop category, with its name on a brass plate, and the books
standing on it are the products in that category. Every book is turned a little, each by its own amount, so its cover
and its spine both show. Hovering a book (or tabbing to it) turns it face out and lifts it.

Under each book are its price and a **+**. Press **+** and the book slides off the shelf toward the reader, its cover
swings open to the first page with the book's first line, it closes, and it drops flat onto **the pile**: a small tray
at the bottom of the screen that stacks a coloured spine for every book added, with the count, the total and a link to
the cart. The header's cart count goes up with it, because the pile is the Shop's own cart.

It suits bookshops, record and comic shops, stationers, and anything sold in spines.

*Needs Animation Engine 1.6.24 or later and the Shop 1.0.1 or later.*

*From Book Shelf 1.0.3, adding to the cart goes through the Shop's shared cart (`window.fwShopCart`, Shop 1.0.16 or later), so it adds to the cart, updates the cart count and answers the same way as every other selling element. With an older Shop, **+** opens the book's page instead. See [For developers](/extensions/shop/developers#adding-to-the-cart-from-your-own-element-windowfwshopcart).*

**See it live:** the [Book Shelf demo page](https://demos.unysonplus.com/animation-engine/book-shelf/) shows a painted
case with picture lights, a walnut case whose pile is always shown, a black case eight books across, and the pile
with its bookplate.

<img src="/img/animation-engine/book-shelf/examples.webp" alt="Left, a painted off-white bookcase with three brass picture lights and three shelves labelled Slow Fiction, Maps and Far Places, and Nature and Seasons, eight books on each, every one turned to show its cover and spine, with a price and a yellow plus button under it. One book has come off the top shelf and lies open: the inside of its cover is dotted, with a small paper bookplate, and the first page reads Chapter one, There were eleven apple trees and my grandmother knew each of them by name. Right, the same bookcase on a phone, three books showing per shelf, and at the bottom a dark bar with one gold spine, 1 book, $11.73 and a View pile button." width="1568" />

## Add it

Builder palette → **Animation Engine** → **Book Shelf**.

1. In **Shop › Products**, give every book its **cover as the product picture**, the **author as its short
   description**, and start its **description** with the book's first line (the first paragraph is used).
2. In **Books**, pick the **Categories**: one shelf each, top to bottom in your order. Or choose **Every category with
   products**.
3. Put it in a full-width section: the bookcase fills the width it is given.

Products without a picture are left out (in the page builder, a note names them). A product that cannot go straight
into the cart gets no **+**, only its link: one whose add-ons must be chosen first, one that is out of stock, and one
whose price is hidden. A product with options (size, binding) adds its first available option.

## How each book is made

| Part | Comes from |
| --- | --- |
| **Cover** | The product picture. |
| **Title** (on the spine, and the link to the product page) | The product name. |
| **Author** (the small line on the spine, and in the description read out) | The product's short description. |
| **Spine colour** | The colour of the cover's left edge, picked from the picture when the page loads. The text on it turns black or white to stay readable. If the picture cannot be read (a picture served from another site), the **Spine colour** option is used. |
| **First line** | The first paragraph of the product description, up to about 240 characters. |
| **Price** | The product's price, as the Shop shows it. |

## The pile

The pile is one tray per page, however many bookcases the page has: at the bottom right on wide screens, and a bar along
the bottom on phones.

- By default it appears with the first book added (**Show the pile**: **From the first book added**), sliding in while
  the book is still in the air, so it never covers the shelves before anyone uses it. **Always** shows it from the start,
  with its **Empty pile** words and the **Hint under it**.
- It stacks the last eight spines, shows how many books were added and their total, and links to the cart with **Cart
  link**.
- It counts the books added from the shelves during the visit (it is kept while the visitor moves between pages), not
  everything in the cart.
- Off (**The pile** = No), **+** still adds the book to the cart, the book still opens, and it then drops away.

## Keyboard, screen readers and less motion

- Each book's cover is a link to its product page; each **+** is a button named "Add *title* to your pile". Both can be
  reached with Tab, and a focused book turns face out like a hovered one.
- Each shelf is a group named after its category. When a book is added, screen readers hear "*Title* added to your pile.
  2 books, £21.40."
- **Less motion** (the visitor's system setting): no flight and no opening. The spine just appears on the pile.
- Only the first shelf's pictures load at once; the others load as they come near the screen. The books rise into place
  the first time each shelf comes into view (**Books rise in**), with no shift in the layout.

## Options

### Books

| Option | What it does |
| --- | --- |
| **Shelves** | **These categories, in this order** or **Every category with products** (by name). |
| **Categories** | One shelf each, top to bottom. |
| **At most this many shelves** | 1 to 12 (4). |
| **Books per shelf** | At most (12). A shelf with more than fit scrolls sideways. |
| **Order on a shelf** | Your own order, newest, title, or price (lowest or highest first). |

### Bookcase

| Option | What it does |
| --- | --- |
| **Bookcase** | **Painted off-white** (cornice, panelled sides, plinth), **Walnut** or **Black**. |
| **Shelf labels** | The brass plate with the category name. |
| **Corner rounding** | 0 to 40 px (14). The case is cut to the rounded corners and keeps its shadow. Use 0 for a case that runs to the edges of the screen. Book Shelf 1.0.2 or later. |
| **Picture lights** | Three brass lamps along the top with a warm glow (one on phones). |
| **Books across** | How many books fill the width (12); the books are sized to fit, from 70 to 150 px wide. On phones they are 96 px wide and the shelf scrolls sideways. |
| **Turn, least** / **Turn, most** | How far each book is turned to show its spine, in degrees (36 to 46). Each book gets its own turn between the two. |
| **Spine colour** | Used when a cover's colour cannot be read (empty = a dark green). |
| **Books rise in** | The entrance as each shelf first comes into view. |

### The pile

| Option | What it does |
| --- | --- |
| **The pile** | On or off (above). |
| **Show the pile** | **From the first book added** or **Always**. |
| **Pile name** | Read out to screen readers ("Your pile"). |
| **Empty pile** / **Hint under it** | The words while it is empty, when it shows always. |
| **Cart link** | The button's words ("View pile"). |
| **Words after the total** | On wide screens, e.g. "kept at the counter or posted". |
| **Open to the first line** | The book swings open for a second before it goes on the pile. |
| **First page heading** | Above the first line ("Chapter one"). |
| **Bookplate** / **Bookplate, small line** | The paper label inside the cover: the site name by default, and a small line under it such as "Booksellers". |
