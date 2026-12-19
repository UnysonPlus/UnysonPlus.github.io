---
sidebar_position: 11.34
title: Product Builder
slug: /product-builder
description: A product builder for WordPress. Visitors build a burger, a cake or a gift box by clicking its parts. Each part drops into place and stacks up, an order list keeps the total, and a last button closes the box and adds the build to the WooCommerce cart, a form or a link.
keywords: [product builder, product configurator, build your own, wordpress product builder, woocommerce product builder, burger builder, custom order]
---

# Product Builder

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Product Builder in the **Animation Engine** group.
Sites that already use it keep it. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

**Product Builder** lets visitors put a product together by clicking its parts, and watch it come together. Each part is a picture that **drops into place**: a burger patty falls onto the bun and bounces, a cheese slice floats down, a sauce squeezes on, and the fries slide in beside it. Parts keep their order on the stack whatever order they were clicked in, so adding a patty later lifts the top bun out of the way and drops the patty underneath. An **order list** keeps a running total, and a last button **closes the box** and sends the build on: to the **WooCommerce cart** as one product carrying every chosen part, to a **form** on the page, or to a **link**.

It is not 3D. Every part is a cut-out picture, so it stays light and quick on any phone.

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/product-builder/)**: build a burger with fries and a drink.

<img src="/img/animation-engine/product-builder/build.webp" alt="A burger built in a takeaway tray: bun, patty, cheddar, lettuce, tomato and a sesame top, with fries and a drink beside it" width="707" />

## Where to find it

Builder palette → **Animation Engine** → **Product Builder**. It needs the Animation Engine extension, version 1.5.90 or later. Adding builds to a cart needs WooCommerce.

## What it is for

- **Food**: burgers, sandwiches, pizzas, salads, bowls, sundaes.
- **Cakes and bakes**: tiers, fillings, toppings, a message.
- **Gift boxes and hampers**: pick what goes in, then close the lid.
- **Flowers**: a bouquet stem by stem.
- **Made-to-order goods**: a keyboard, a bike, a piece of furniture, shown as layered pictures.

## How it works

The element has a **stage** (the picture where the product is built) and a **panel** of choices beside it.

- **Groups** are the steps of the build: Bun, Patty, Cheese, Toppings, Sauce, Top, Sides. A group lets visitors **pick one** (a new choice replaces the last) or **add several**, with an optional limit, and it can be **required**.
- **Parts** are the choices in each group. Each has a picture, a price, its size on the stage and **how it arrives** (drops in, floats down, squeezes on, pours in, slides in, fades in).
- **Stacking**: a part sits on top of the parts of the groups listed before it. The groups are listed **from the bottom of the stack up**, so the order is always right: a later patty lands between the bun and the cheese, and the layers above lift to make room.
- **The side spot**: parts of a group placed "on the side" (fries, a drink, a candle) line up next to the stack instead of on it.
- **The order list** shows every chosen part with its price, a × to take it out again, and the total.
- **Finishing**: when every required group has a part, the finish button drops the lid on the box and sends the order on.

<img src="/img/animation-engine/product-builder/order.webp" alt="The order list: each part with its group and price, a remove button on each, the total and the Close the box button" width="506" />

## Make the pictures

The pictures make the element, so they need some care:

1. **Draw every part from the same angle and scale**, as see-through PNG or WebP cut-outs, trimmed close. A part photographed from a different angle will not sit right on the others.
2. Make the **box** pictures the size of the whole stage: the open box (behind the parts), optionally its front wall (drawn over the parts, so they sit inside it), and the lid (dropped on at the end). All three are optional; without them the parts stand on the stage colour.
3. For a stack, make each part's picture **centred on the stack's middle**, and its **bottom edge** where it rests. A part that reaches lower than where it rests (a cheese slice with its corners hanging over the edge) uses **Hangs below its place**.

The demo's pictures were rendered in **Blender** with one camera for every part, so they line up exactly. The AI Dev Kit can do the same: ask your AI agent to model the parts and render each one on a see-through background from one camera.

## Box tab

| Option | What it does |
|---|---|
| **Product name** | Shown above the order list, and used as the product's name in the form text, the link and the event. |
| **Open box (behind)** | The picture behind the parts: a box, a tray, a plate, a vase. Fills the stage. |
| **Box front (in front)** | The front wall of the box, drawn over the parts. |
| **Lid** | Drops onto the box when the visitor finishes. |
| **Stage shape** | The stage's height as a percentage of its width. 75 is 4:3. Make the box pictures the same shape. |
| **Stack: centre across / floor** | Where the stack stands: its middle, from the left edge, and the height the first part lands on, from the bottom. |
| **Side spot: centre across / floor / gap** | Where the side parts line up, and the gap between them (below 0 they overlap). |

## Groups tab

| Option | What it does |
|---|---|
| **Group name** | Shown in the panel and the order list, and used to link parts to the group. |
| **Visitors** | **Pick one** (a new choice replaces the last; clicking the chosen one again takes it out unless the group is required) or **Add several**. |
| **Most parts** | For "add several": the most parts the group takes. 0 is no limit. |
| **The same part more than once** | For a double patty or extra cheese: each click adds another, and the button shows ×2, ×3. |
| **Required** | The finish button waits until this group has a part, and says which group is missing. |
| **Its parts go** | **On the stack**, **On the side**, or **Nowhere on the stage** (list only: a size, a gift note, a delivery choice). |

## Parts tab

| Option | What it does |
|---|---|
| **Group** | The group's name, as written in the Groups tab. A part naming a group that is not listed gets a group of its own. |
| **Name** | Shown on its button and in the order. |
| **Picture** | The see-through cut-out drawn on the stage. |
| **Button picture** | Optional. A different picture for the button; blank uses the main one. |
| **Price** | Added to the total. 0 or blank is free. |
| **Width** | The picture's width as a percentage of the stage's width. |
| **Adds to the stack** | How much higher the next part lands, as a percentage of this picture's height. 100 puts the next part on top of the whole picture; a thin part adds little (a sauce: 3 to 15; a cheese slice: 2 to 5). |
| **Hangs below its place** | For a part that reaches lower than where it rests, such as a cheese slice or a lettuce leaf wider than the bun. |
| **How it arrives** | **Drops in and bounces**, **Floats down** (it sways like a leaf), **Squeezes on** (drawn across from one side, for a sauce), **Pours in** (fills from the bottom), **Slides in from the side**, **Fades in**. |
| **Chosen at the start** | The build opens with this part already in place, such as the bun. |

## Order tab

| Option | What it does |
|---|---|
| **Starting price** | Charged before any part, for example for the box. |
| **Currency** | Three letters (USD, EUR, GBP). Blank uses WooCommerce's currency, or USD without it. Prices are shown in the visitor's own number format. |
| **Show prices** | Off for a build that is not priced by its parts (a sample box, a quote). |
| **When the visitor finishes** | What the finish button does after the lid drops; see below. |
| **Finish button**, **Message when finished**, **"Start again" button** | The words. `{total}` in the message becomes the total. Blank "Start again" hides that button. |

### When the visitor finishes

- **Adds it to the WooCommerce cart.** Choose a simple WooCommerce product that stands for every build ("Build your own burger") by its **product ID**. The build goes into the cart as one line of that product, priced at the build's total, with the chosen parts listed under it by group (Patty: Beef patty ×2; Toppings: Lettuce, Tomato). The parts are saved on the order too, so they show in the order screen and its emails. **Then** stays on the page (a "View cart" link appears), or goes to the cart or the checkout.
- **Fills in a form on the page.** A CSS selector for the field that receives the order as text (`#order textarea`, `[name="message"]`). The page scrolls to it. This works with any form, including the Unyson+ Forms extension.
- **Opens a link with the order.** `{order}` becomes the order as text and `{total}` the total, both made safe for a link. Without either, `?order=…` is added. A WhatsApp, email or text-message link works too (`https://wa.me/15551234567?text={order}`).
- **Shows a message.** Just the message, for a build that is only for fun or for a quote someone follows up by hand.
- **Only sends an event**, for your own code (below).

The order as text looks like this:

```
Your burger:
- Bun: Brioche bun ($2.00)
- Patty: Beef patty ×2 ($7.00)
- Cheese: Cheddar ($0.80)
- Top: Sesame top
Total: $9.80
```

### Prices are worked out again on the server

The browser never decides what a build costs. The element prints its prices with a **signature** made from your site's secret keys; when a build goes to the cart, the server checks that signature, checks the choice against the groups' rules (one per "pick one" group, the limits, the required groups) and works the total out again. A visitor who edits the page's prices gets "This page has changed since it was opened" instead of a cheaper burger. Changing the element's prices in the builder takes effect at once; a visitor with the old page open is asked to reload.

## Look tab

| Option | What it does |
|---|---|
| **Choices panel** | Right or left of the stage, or below it. On narrow screens it always goes below. |
| **Stage background**, **Panel background**, **Accent**, **Text** | The colours. The accent marks chosen parts and colours the finish button. |
| **Rounded corners** | For the stage and the panel. |
| **Shadow under the parts** | A soft shadow under each part, so the layers read as layers. |
| **Bounce** | How much a part squashes and bounces when it lands. 0 just lands. |
| **Speed** | 1 is normal; 2 twice as fast. |

## Advanced tab

*Needs Animation Engine 1.6.8 or later.* CSS ID, CSS class, Custom CSS (write `selector` for this element) and position, as on
the other elements. The **Effects** tab (opacity, shadow, outline, transform, filters) applies to the whole element too.

## Phones and reduced motion

On a phone the panel goes below the stage, and the stage **stays at the top of the screen** while the visitor scrolls through the choices, so every part is seen landing. If your theme has a sticky header, set the CSS variable `--pb-top-narrow` (default 72px; `--pb-top` on wide screens, default 90px) on the element in its Custom CSS to leave room for it.

<img src="/img/animation-engine/product-builder/phone.webp" alt="The Product Builder on a phone: the burger in its tray at the top, the choices below" width="390" />

Visitors who ask their device for **less motion** get every part placed at once, with no drops, bounces or lid fall. Every choice is a real button, the order list and the total are text, and each change is announced to screen readers ("Cheddar added. Total $9.80.").

## Events and your own code

When the visitor finishes, the element sends a `upw:product-builder` event (it bubbles to `document`):

```js
document.addEventListener('upw:product-builder', function (e) {
  // e.detail: { title, lines: [{ group, name, qty, price }], total, currency, text }
  console.log(e.detail.text);
});
```

Another element or a link can also choose a part:

```js
window.upwProductBuilder.choose('#my-builder', 'Bacon'); // the element's CSS id, then the part's name
```

A shop other than WooCommerce can take the build with the PHP filter `upw_product_builder_add_to_cart`: it receives the checked build (`cfg`, `lines`, `total`) and returns an array (the answer to the browser) or a `WP_Error`.

<img src="/img/animation-engine/product-builder/closed.webp" alt="The lid dropped onto the box after the visitor finished" width="707" />

## Limits

- It builds by clicking. Dragging parts into place is not planned: clicking works the same with a mouse, a finger and a keyboard.
- Pictures stack straight up from one point, which suits layered products (food, cakes, flowers, gift boxes). A product whose parts go in many different places is better as a series of **Image Sequence** frames or a **Model Viewer** model with named parts.
- With WooCommerce, the build is one product whose price is the build's total. Stock is counted for that one product, not for each part. The Unyson+ Shop extension's cart is not supported yet.
- Each visitor sees prices in the currency set on the element; WooCommerce currency switchers do not convert them.
