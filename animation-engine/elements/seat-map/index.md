---
sidebar_position: 12.9995
title: Seat Map
slug: /seat-map
description: A seating plan to book seats on. Visitors pick their seats on a drawn plan of the room, see the price of each band, let it find the best seats together, and add them to the cart. What is taken updates as people book.
---

# Seat Map

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Seat Map in the **Animation Engine**
group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A booking page for a theatre, a cinema, a concert hall, a lecture room or a dinner show. The element draws the room from
a performance's seating plan: the stage at the top, then each section (Stalls, Circle) with its rows, aisles and seats,
coloured by price band. A visitor clicks or taps seats to pick them, sees the seats and the total under the plan, and
adds them to the cart in one go. Seats already sold are grey and cannot be picked, and the plan checks every few
seconds for seats someone else has just bought.

The seats are made in the [Shop](/extensions/shop): a performance is a Shop product with a **Seating plan**, where each
seat is one item in stock. Write the plan there first; see [Seats](/extensions/shop/seats). The element only shows it
and books it, so a change to the plan, a price or a sale shows up here at once.

*Needs Animation Engine 1.6.24 or later and the Shop 1.0.11 or later.*

<img src="/img/animation-engine/seat-map/plan.webp" alt="A seating plan for Hamlet with a date picker, Fri 12 March 7.30pm chosen. A price key shows Premium $65, Standard $45 and Circle $30. Under a curved stage, the Stalls have rows A to L split by an aisle: three red Premium rows with a wheelchair space and a companion seat, then blue Standard rows, with four seats in row G ticked. Two seats in row A are greyed out. A tooltip reads Stalls C3, Premium, $65.00, Wheelchair space, Free. Under the Stalls, five grey Circle rows. At the bottom: Find me 4 seats together, Best seats; Standing $15.00 with a counter; 4 seats: Stalls G7 to G10, Total $180.00; Clear and Add to cart." width="1280" />

## Add it

1. In **Shop → Products**, make the performance and fill in its **Seating plan** box: the price bands, the rows, and
   **Make seats**. See [Seats](/extensions/shop/seats).
2. Builder palette → **Animation Engine** → **Seat Map**. Put it in a section (or a flexbox) of normal width.
3. In **Performance**, choose the performance.

Several dates of one show: put every date in one Shop category and choose **The performances in these categories, with
a picker**. A row of dates then shows above the plan, and a click on one loads its plan.

## Performance

| Option | What it does |
| --- | --- |
| **Show** | **One performance**, or **The performances in these categories, with a picker**. |
| **Performance** | The product, for **One performance**. Only products with a seating plan are shown on the page. |
| **Categories** | For the picker. Products in them without a seating plan are left out. |
| **Order in the picker** | **Your own order, then oldest first** (the product's order in the Shop), **Name** or **Newest first**. |
| **Picker label** | Words before the dates, such as "Choose a date". Empty = no words (screen readers still hear "Choose a performance"). |

## Plan

| Option | What it does |
| --- | --- |
| **Heading** and **Heading tag** | Empty = the performance's name. H2 (the default), H3 or a paragraph. |
| **Seats** | **Chairs** (a back and a seat; the default) or **Dots**. |
| **Seat numbers on the seats** | Off by default. The number always shows in the tooltip when a seat is pointed at or reached with the keyboard. |
| **Price key** | The price bands with their colours and prices, plus Taken and Your pick, above the plan. On by default. |
| **Best available** | A "Find me N seats together" box. On by default. |
| **Leave no single seat** | Best available never leaves one empty seat alone at the end of a run, where nobody would buy it. On by default. |
| **Check what is taken every** | In seconds (20; 10 to 120). The plan also checks when the visitor comes back to the tab. |

What each seat shows comes from the Seating plan:

- **Its band colour** while it is free, **grey** once it is sold (or held at a checkout), and **pale grey** when it is a
  house seat that is not on sale.
- **A wheelchair sign** on a wheelchair space and **a ring** on a companion seat.
- **A small orange dot** on a seat with a restricted view; the tooltip says "Restricted view".
- **Your pick:** the picked colour with a tick. Seats already in this visitor's cart show the picked colour faded, and
  the tooltip says "In your cart".

**Standing places**, when the plan has them, show under the plan with their price, how many are left and a − / +
counter.

## Best available

The visitor types how many seats they want and clicks **Best seats**. The element looks for that many free seats side by
side in one row, never across an aisle, and picks the run that is about a third of the way back from the stage and
nearest the middle of the row. Runs with a restricted view seat count as worse, wheelchair spaces and companion seats
are left for the people who need them, and with **Leave no single seat** a run that would leave one lonely seat at its
side is skipped. The picks replace what was picked before, and the visitor can still change them on the plan. When no
row has that many free seats together, it says so and asks them to pick on the plan.

## Colours

| Option | What it does |
| --- | --- |
| **Background** | Empty = none: the section's own. A colour puts the element in a rounded box of that colour. |
| **Text colour** | Empty = the section's text colour. |
| **Picked seats** | Empty = the theme's main colour. Also the date picker's chosen date and the plain button. |
| **Taken seats** | Grey by default. |
| **Stage** | Near black by default. |
| **Button style** and **Button label** | A Button preset from **Theme Settings → General → Buttons**, so it matches the site's other buttons (empty = a round button in the picked colour), and its words ("Add to cart"). |

## Booking

**Add to cart** puts every picked seat and the standing places in the cart at once. A seat someone bought a moment
earlier is refused, marked taken and named in a message; the others still go in. After adding, the message says "Added
to your cart" with a **View cart** link, and every cart count on the page updates.

- **The seat limit** set in the Seating plan counts the seats already in the cart too. The element stops a visitor
  picking more and says why; the cart refuses more as well, so it holds even without the element.
- **Seats are not held while they sit in a cart.** They are held when the visitor goes to checkout, so a seat in one
  person's cart can still be bought by someone quicker. The plan's regular check shows it, takes it out of the pick and
  says so ("Seat Stalls A5 was just taken, so it was taken out of your pick").
- **While the shop is not selling online**, the button becomes **See it** and opens the performance's page. Visitors
  can still look at the plan and the prices.

## On phones

<img src="/img/animation-engine/seat-map/phone.webp" alt="The Hamlet seating plan on a phone: the two dates and the price key at the top, then the stage and the Stalls, cut at both sides because the plan scrolls sideways, with two seats in row G ticked. Under the Circle: Find me 2 seats together, Standing $15.00, 2 seats: Stalls G9, Stalls G10, Total $90.00, and a wide Add to cart button." width="366" />

Seats never get smaller than about 24 px, so they stay easy to tap. A room too wide for the screen scrolls sideways,
opening on the middle of the stage, and the seats cut at both sides show there is more. The summary and the button stack
under the plan, the button full width.

## Good to know

- **Keyboard:** the plan is one stop on the Tab key. The arrow keys move between seats (up and down go to the nearest
  seat in the next row), **Home** and **End** go to the ends of the row, and **Enter** or **Space** picks or unpicks.
  Each seat is a button that reads its row and number, band, price, any wheelchair, companion or restricted view, and
  whether it is free, taken, in the cart or picked.
- **Less motion:** when someone has asked for less motion, nothing animates: seats change colour at once.
- **Without JavaScript** the element shows a link to each performance's page, where the seats can be chosen from the
  product's own list.
- **Speed:** the plan is drawn from a small block of data in the page, with no pictures to load. The element adds about
  16 KB of script and 7 KB of CSS, and each check for taken seats is one small request.
- **In the page builder and in the Live Editor** the plan shows the seats as they are, standing still; it does not
  check for changes and a click picks nothing.
- **The Shop:** adding goes through the Shop's `fw-shop/v1/seats/add` route, like the [Product Stage](/animation-engine/product-stage)
  adds through the Shop. The document gets a `fw-shop-cart-changed` event and the element a bubbling
  `fw-shop-cart-added` event.
- The parts have their own classes for restyling: `.sc-seats__head`, `.sc-seats__shows`, `.sc-seats__show`,
  `.sc-seats__key`, `.sc-seats__plan`, `.sc-seats__stage`, `.sc-seats__seat` (with `.is-taken`, `.is-house`,
  `.is-mine`, `.is-picked`), `.sc-seats__tip`, `.sc-seats__best`, `.sc-seats__standing`, `.sc-seats__sum`,
  `.sc-seats__add`, `.sc-seats__note`.
