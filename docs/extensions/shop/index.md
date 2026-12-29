---
sidebar_position: 1
title: "Shop — An Online Store Built Into Unyson+"
sidebar_label: "Shop"
description: "Shop is the store built into Unyson+: physical, digital and service products with options and variants, stock with a history, a cart and a one-page checkout paid through the shared Payments system, delivery zones, orders and their emails, Import / Export, and a catalog mode that shows products and takes enquiries without selling."
keywords: [wordpress online store, wordpress cart and checkout, wordpress product catalogue, wordpress catalog mode, wordpress product variants, request a quote wordpress, product enquiry form, wordpress stock management, wordpress shop without checkout, unyson shop]
---

# Shop

Shop is the store built into Unyson+. You add your products once, and they appear on a shop page, on category
pages, on a page of their own, and anywhere you place the **Products** element.

:::note[Two ways to run it]
A shop starts in **catalog mode**: it shows your products and takes enquiries about them, with no cart.
Click **Start selling online** in **Shop → Settings** when you are ready, and it gets a cart, a checkout and
orders. You can switch back at any time; nothing you added is lost. [Selling →](/extensions/shop/selling)
:::

<img src="/img/extensions/shop/shop-page.png" alt="The shop page: category links across the top, then a grid of product cards, each with a picture, a name and a price; two carry a Sale flag" width="878" />

## What it does

- **Products of three kinds**: physical things you ship, digital files people download, and services.
- **Options and variants**: sizes, colours or any other choice, each combination with its own price, stock,
  SKU and picture. [Products →](/extensions/shop/products)
- **Add-ons**: extras picked with a product and sold as one line, such as toppings for a bowl or the six
  flavours in a box, with their own prices, rules and stock. [Add-ons →](/extensions/shop/add-ons)
- **Stock** you can count, with a "running low" warning and a history of every change. [Stock →](/extensions/shop/stock)
- **Seats** for a play, a concert or a screening: one product per performance, rows typed as text, price bands,
  wheelchair, restricted-view and house seats, standing room, and seats that are never sold twice. [Seats →](/extensions/shop/seats)
- **A cart and a one-page checkout**, paid through the shared [Payments](/extensions/payments) system: card,
  PayPal, bank transfer, GCash and the other regional providers, discount codes, tax and invoices.
  [Selling →](/extensions/shop/selling)
- **Delivery prices** by country and postcode: one price, by weight, free from an order value, collect in
  person. [Delivery →](/extensions/shop/delivery)
- **Orders** with a To do list, tracking numbers, refunds, a history and emails to the buyer and to you.
  [Orders →](/extensions/shop/orders)
- **Catalog mode**: show prices to everyone, to nobody or only to people who are logged in, and end each
  product in an enquiry button. [Catalog mode →](/extensions/shop/catalog-mode)
- **Import / Export**: a spreadsheet of products, and a full file to move a shop to another site.
  [Import / Export →](/extensions/shop/import-export)
- **Extra fields** from the [Custom Fields](/data-modeling/custom-fields) extension, shown as specifications.

## Switch it on

1. Go to **Unyson+ → Extensions**, find **Shop** and click **Download**, then **Activate**.
2. A **Shop** item appears in the admin menu, with Products, Categories, Tags, Stock, Enquiries,
   Import / Export and Settings (and Orders and Delivery once the shop sells).
3. Open **Shop → Products → Add product**. [How to fill a product in →](/extensions/shop/products)

Your shop page is at `your-site.com/shop/`. Add it to your menu like any other link.

## What visitors see

### The shop page and category pages

The shop page lists every published product, newest first unless you set an **Order** on a product. Each
category has a page of its own, linked across the top.

- **Products in a row**, **Products in a row on phones** and **Products on a page** are in **Shop → Settings → The shop page**.
- **Heading** (same place) is the title at the top of the shop page, "Products" when empty. Write your own, such as
  "All the books": it is also the page's title in the browser tab and in search results (unless the SEO extension has
  its own title for the page). A category page is headed with the category's name alone, for example "Fiction".
- A product on sale shows its old price crossed out and a **Sale** flag. A product that ran out shows
  **Out of stock**.

### The product page

<img src="/img/extensions/shop/product-page-chosen.png" alt="A product page: the picture and its gallery on the left; on the right the category, the name, the price, the short description, a Size choice and a Colour choice as swatches, the stock line, the Ask about this product button, and the SKU and tags" width="878" />

- Choosing an option changes the **price**, the **stock line**, the **SKU** and the **picture** to that
  variant's.
- A choice that is out of stock, or that you do not offer, is shown faded and crossed out.
- The button says **Add to cart** while the shop sells. To say something else ("Add to my pile", "Book it"), fill in
  **Add to cart button** in **Shop → Settings → Checkout**. The Products element's own Add to cart words are set on
  the element.
- Under it come the **Description**, the **specifications**, and **You may also like** (other products from
  the same categories).

A product you design in the page builder is shown as you designed it, instead of this layout.

### The Products element

To show products on any page, add the **Products** element in the page builder (Components tab).

| Setting | What it does |
| --- | --- |
| **Show** | All products, the featured ones only, or the ones on sale only |
| **Categories** | Limit the grid to some categories |
| **Hide what is out of stock** | Leave out products that ran out |
| **Number of products** | How many to show |
| **Order by** | Your own order, newest, name, price or random |
| **Pages** | Numbered pages under the grid |
| **Products in a row** | 1 to 6 on a wide screen. Tablets show at most two. |
| **Products in a row on phones** | 1 (the default) or 2 on a phone, 480 px wide and narrower. Two suits small products with short names, such as buns or prints; one gives each photo the full width. It is never more than the row above. |
| **Heading tag of a product name** | Pick by its place in the page's outline |
| **Show the price / category / short description** | What each card carries |
| **Add to cart button** | Off by default. On: a product with nothing to choose (no options, no add-ons) gets **Add to cart** on its card, which adds one to the cart without leaving the page; the rest get **Choose options**, which opens the product page. A product that is out of stock gets no button. Shown only while the shop is [selling](./selling.md) and the price shows |
| **Button text** / **Button text for products with choices** | Your own words for the two buttons. Empty: "Add to cart" / "Choose options" |

When **Add to cart** is pressed the button reads **Added** for a moment, the header's cart icon counts up, and
screen readers hear "Added to your cart." If it cannot be added (sold out meanwhile, too many in the cart), the
reason shows under the button.

## Extra fields (specifications)

Ingredients, materials, dimensions, care instructions: anything a product needs that Shop has no field for.

1. Switch on the [Custom Fields](/data-modeling/custom-fields) extension.
2. Add a field group and set **Show on post types** to **Products**.
3. The fields appear on every product's editing screen. Fill them in.

On the product page each group becomes a table under the description, with the group's title as its heading.
Empty fields are left out. Text, numbers, choices, switches, links, pictures and files are shown as they are;
a field that needs a design of its own (a gallery, a map, a repeater) is left for the page builder.

A physical product's **weight** and **size** are shown the same way, under **Shipping details**.

## Settings

**Shop → Settings** has these parts.

| Part | What is in it |
| --- | --- |
| **What the shop does** | Catalog mode or selling online, with what is still to set up. [Selling →](/extensions/shop/selling) |
| **Checkout** | (when selling) the cart and checkout pages, who can buy, terms, new-order emails, order numbers, the Add to cart button's words |
| **Prices and products you do not sell online** | Whether prices show, and what the button on a product does. [Catalog mode →](/extensions/shop/catalog-mode) |
| **Money and measures** | The currency your prices are in, and the units for weight and size |
| **Stock** | The "running low" level, and the address that is told about it. [Stock →](/extensions/shop/stock) |
| **Packing slips** | (when selling) the return address and the note printed on packing slips. [Orders →](/extensions/shop/orders#packing-slips) |
| **The shop page** | The heading, products in a row, products in a row on phones, products on a page, and the three addresses |

- **Currency**: once the shared [Payments](/extensions/payments) system is switched on, the shop uses its currency, so
  prices and payments always agree.
- **Addresses**: the shop page (`shop`), a product (`product`) and a category (`product-category`). The three
  must differ. Changing one changes every product's address, so set them before you share links. On a site
  that also runs WooCommerce they start as `catalog`, `catalog-item` and `catalog-category`, because
  WooCommerce uses the usual ones.

## In a Starter Site

A [Starter Site](/extensions/template-library/starter-sites#a-shop) exported from a site with a shop carries its
products, categories, add-ons, delivery zones and settings, with its own Cart and Checkout pages, and turns Shop (and
Payments, when it was selling) on where it is imported. The Products elements on its pages then show the new products
straight away. The shop's notification emails stay behind, and no orders travel.

## Limits of this version

- **No customer account page with past orders yet**, no abandoned-cart emails and no reports. See the
  [roadmap](/extensions/shop/roadmap).
- **Up to three options, and 200 variants, per product.**
- **No product search or filters** on the shop page yet.
- **Products do not appear in search engines' shopping listings** yet. Product structured data comes with the
  SEO connection later on the roadmap.

For developers: [the Shop API](/extensions/shop/developers).
