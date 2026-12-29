---
sidebar_position: 4.6
title: "Product Builder: Build a Bowl, Pizza or Plate From Above"
sidebar_label: "Product Builder (build it from above)"
description: "The Unyson+ Shop's Product Builder element lets customers build one product from its add-ons and watch it come together: a bowl, plate or pizza seen from straight above fills as they tap or drag each choice in, with step tabs, Undo and the price on the Add to cart button."
keywords: [build your own bowl wordpress, burrito bowl builder, poke bowl builder, salad builder wordpress, pizza builder wordpress, food product configurator, add-ons builder, visual product builder, restaurant online ordering wordpress]
---

# Product Builder: build it from above

The **Product Builder** element (shortcode `shop_product_builder`) turns one product's [add-on groups](./add-ons)
into a small game: the customer sees the bowl (or plate, or pizza) from straight above and watches it fill as
they pick. It is made for food built in steps, such as a burrito, poke or salad bowl, a pizza, or a plate with
sides. For a box of several items counted with **+** and **−**, use the [Product Form](./product-form) instead.

<img src="/img/extensions/shop/product-builder.png" alt="A Product Builder: a paper bowl from above holding rice, chicken, steak and six toppings, beside step tabs (Base, Protein, Toppings, Salsa), a tray of toppings with ticks on the chosen ones, Undo and an Add to cart button showing £18.00" width="1280" />

Everything it sells comes from the product. Its groups become the steps, their choices become the dishes in the
tray, and the prices and pictures are read from the product each time the page loads. Change a price or mark a
choice "out today" on the product, and the builder changes with it.

## What the customer sees

- **The container from straight above.** This is your own picture of the bowl or plate, or a plain drawn bowl.
  It says "Pick a base to start." until the first pick.
- **A lid** (optional): a paper disc with your name on it and an **Open** tab. It lifts off when the customer
  clicks Open or picks the first choice. It goes back on when the bowl is added to the cart.
- **Step tabs**, one per add-on group (Base, Protein, Toppings, Salsa). A tick shows on the steps that have a
  choice. After the first step is chosen, the next step opens by itself.
- **A tray of dishes** for the open step. Each dish shows its photo, its name and its price ("+£0.80", or
  "Included"). The customer taps a dish, or drags it into the bowl. Tapping a chosen dish takes it out again.
  Dishes go grey once the step is full, and a sold-out choice says so.
- **A hint line** with the step's rule ("Choose 1 to 2"), how many are chosen and how many more are allowed, and
  what is still missing ("Add a protein to finish.").
- **How each choice lands:**
  - The **first group** (when it takes one choice) fills the whole floor: rice, a salad bed, a pizza base.
  - **The other groups** land in places round the rim. A choice with a **cut-out picture** lands whole, as a
    heap with a soft shadow. A choice without one lands as a soft round dollop of its photo.
  - The **middle group** (optional, for sauces and dressings) lands as dollops in the centre, set apart so
    none covers another.
- **Undo** takes back the last pick, swap or removal, one at a time.
- **Add to cart, with the price on the button.** It stays off until every step has its minimum. When it is
  pressed, the lid goes back on, the bowl flies to the cart icon in the header, the count goes up, a message says
  "Added to your cart · £18.00", and a fresh bowl is laid out.
- **On a phone** the tray scrolls sideways, and Undo and Add to cart sit in a bar fixed to the bottom of the
  screen while the builder is in view.
- **Reduced motion:** nothing flies and nothing bounces. Picks appear in place and the lid simply opens.
- **Without JavaScript** the element shows a button to the product's own page, where the same add-ons are an
  ordinary form.
- **Nothing jumps while the page loads.** The first step, its choices and the Undo / Add to cart bar are in the
  page from the start, so the builder takes its full room before its script runs and the content below it never
  moves (a good layout-shift score in PageSpeed). On a phone the bar's space stays reserved when it lifts into the
  fixed bottom bar.
- **The bowl picture is sized for the screen.** A picture chosen from the Media Library is offered in its smaller
  sizes too, so a phone downloads a small copy rather than the full file.

## How to set it up

1. Make the product under **Shop → Products** and give it **add-on groups** in the order the customer builds,
   for example:
   - Base (choose 1);
   - Protein (choose 1 to 2);
   - Toppings (up to 5);
   - Salsa (up to 2).

   Give every choice a photo. See [Add-ons](./add-ons).
2. Optionally, give each solid choice a **cut-out** too: a see-through picture of just the food, square, with the
   heap in the middle. These are what make the bowl look real. Smooth things (sauces, sour cream) look better
   left as dollops.
3. Turn on selling under **Shop → Settings** (the builder sells, so it needs the cart).
4. In the page builder, add **Product Builder** (under Components) and choose the product.
5. Under **Look**, upload a picture of the empty container from straight above, square, and set **Inside (%)** so
   the food sits on its floor.

A Shop Cart in the header (Theme Settings → Header → Add element → Shop Cart) gives the bowl somewhere to fly to.
Without one, the count still updates and the message still shows.

## Options

**Content**

| Option | What it does | Default |
| --- | --- | --- |
| Product | The product to build. It needs add-on groups. | — |
| The group that fills it | The first group fills the floor, when it takes one choice. Set None to put every group round the rim. | The first group |
| The group that lands in the middle | The last group lands as dollops in the centre (sauces, dressings). | None |
| Move on after the first step | Picking the first step opens the next one. | Yes |
| Empty text | Shown in the empty container. | "Pick a base to start." (from the first group's name) |
| Button text | The add button. The price follows it. | Add to cart |
| Undo text | The undo button. | Undo |
| Added message | Shown after adding; `%s` is the price. | Added to your cart · %s |
| After adding | Fly to the header cart and say so, or also open the small cart there. | Fly and say so |
| Link text without JavaScript | The button to the product page. | Choose your add-ons |

**Look**

| Option | What it does | Default |
| --- | --- | --- |
| Container picture | The empty bowl, plate or box from above. Empty = a plain drawn bowl. | — |
| Inside (%) | How wide the floor is, as a share of the picture; the food is kept inside it. | 90 |
| Inside, up or down (%) | Moves the floor for a container photographed slightly from the side. | 0 |
| Size of each choice (%) | How big a choice lands, as a share of the floor. A crowded rim draws them smaller so they never overlap. | 36 |
| Lid | The paper lid. | Yes |
| Lid text / Small lid text / Lid mark | What is printed on the lid (text defaults to the site name), and an optional small logo. | Site name |
| Open tab text | The tab on the lid. | Open |
| Lid colour | The paper's colour. | Brown paper |
| Lid text colour | The colour of the lid text, which is set in the site's heading font. Empty prints it into the paper in a darker shade of the lid. | A darker shade of the lid |
| Button colour | Add to cart and the Open tab. | The primary colour |
| Step colour | The open step and the ticks. | The secondary colour |
| Fixed Add to cart bar on phones | Keeps Undo and Add to cart at the bottom of a phone screen. | Yes |

Plus the usual **Styling**, **Animations** and **Advanced** tabs.

## Limits

- One product per element, and its default variant. A product with options (size, colour) belongs on its own
  page.
- Each choice is picked once. The builder does not count several of the same choice; that is what the
  [Product Form](./product-form) is for.
- Up to 12 places round the rim. That is the sum of the rim groups' "most" numbers (a group with no limit counts
  all its choices). With more than 12, later picks still count but are not drawn.
- The price on the button is added up in the browser so it can change at once. The price that counts is worked
  out by the shop when the bowl goes into the cart, and is the one shown in the message and the cart.

## For developers

- Shortcode: `[shop_product_builder product="39" middle_group="last" lid_label="Your name"]`
- Cart: `POST fw-shop/v1/cart/add` with `{ variant, qty: 1, addons: { group: { choice: 1 } } }`; the server
  prices it. The element then updates every `[data-fw-shop-count]` and fires `fw-shop-cart-changed` on
  `document`, like the rest of the shop.
- Events (they bubble from the element): `fw-shop-builder-change` `{ picks, ready }` on every pick, and
  `fw-shop-cart-added` `{ line, count, variant, picks }`.
- Filter `unysonplus_shop_builder_choice( $choice, $addon_choice, $product )` changes how a choice is drawn:
  `$choice` is `{ key, label, price, img, big, heap, out }`, and `heap` is the cut-out picture's URL.
- After adding builders to a page by script, call `window.fwShopBuilderScan()`.
