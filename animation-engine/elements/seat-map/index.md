---
sidebar_position: 12.9995
title: Seat Map
slug: /seat-map
description: A seating plan to book seats on, with the room in 3D above it. Visitors pick their seats on the plan or in the room, see the stage from their seat, see the price of each band, let it find the best seats together, and add them to the cart. What is taken updates as people book.
---

# Seat Map

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Seat Map in the **Animation Engine**
group. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A booking page for a theatre, a cinema, a concert hall, a lecture room or a dinner show. Above the plan, the room opens
in 3D: the stage with its curtains parting, the stalls rising row by row and any balcony above them, every seat in its
price colour. A click on a seat picks it and flies the camera to that seat, so the visitor sees the stage from exactly
there before buying. Under the room, the element draws the room from
a performance's seating plan: the stage at the top, then each section (Stalls, Circle) with its rows, aisles and seats,
coloured by price band. A visitor clicks or taps seats to pick them, sees the seats and the total under the plan, and
adds them to the cart in one go. Seats already sold are grey and cannot be picked, and the plan checks every few
seconds for seats someone else has just bought.

The seats are made in the [Shop](/extensions/shop): a performance is a Shop product with a **Seating plan**, where each
seat is one item in stock. Write the plan there first; see [Seats](/extensions/shop/seats). The element only shows it
and books it, so a change to the plan, a price or a sale shows up here at once.

*Needs Animation Engine 1.6.24 or later and the Shop 1.0.11 or later. The 3D room came in Seat Map 1.0.1, its three looks in 1.0.2.*

*From Seat Map 1.0.7, adding to the cart goes through the Shop's shared cart (`window.fwShopCart`, Shop 1.0.16 or later), so it adds to the cart, updates the cart count and answers the same way as every other selling element. With an older Shop it adds the seats as before. See [For developers](/extensions/shop/developers#adding-to-the-cart-from-your-own-element-windowfwshopcart).*

**See it live:** the [Seat Map demo page](https://demos.unysonplus.com/animation-engine/seat-map/) shows a show with
two performances to choose from, round seats, and a plan in a dark boxed panel.

<img src="/img/animation-engine/seat-map/plan.webp" alt="A seating plan for Hamlet with a date picker, Fri 12 March 7.30pm chosen. A price key shows Premium $65, Standard $45 and Circle $30. Under a curved stage, the Stalls have rows A to L split by an aisle: three red Premium rows with a wheelchair space and a companion seat, then blue Standard rows, with four seats in row G ticked. Two seats in row A are greyed out. A tooltip reads Stalls C3, Premium, $65.00, Wheelchair space, Free. Under the Stalls, five grey Circle rows. At the bottom: Find me 4 seats together, Best seats; Standing $15.00 with a counter; 4 seats: Stalls G7 to G10, Total $180.00; Clear and Add to cart." width="1280" />

## The room in 3D

<img src="/img/animation-engine/seat-map/room.webp" alt="The theatre in 3D, seen from high at the back: a gilt arch with red curtains drawn to the sides and a softly lit backdrop at the top, then the stalls fanning round the stage in curved rows, red Premium rows at the front, blue Standard rows behind, and a grey Circle balcony with a gilt rail above the back of the stalls." width="1240" />

The room is built from the same Seating plan as the 2D plan, so nothing extra has to be made:

- **The stalls** (the plan's first section) rise a little with each row and curve to face the stage.
- **Every further section** (a Circle, an Upper circle) becomes a balcony above the back of the stalls, steeper, with a
  gilt rail along its front.
- **Seats** are chairs in their band's colour, glowing faintly while they are free. Taken seats are dark, house seats
  darker, a picked seat is the picked colour and glows, and a seat already in the cart is the picked colour, faded. A
  wheelchair space is a low platform rather than a chair.
- **The stage** has a gilt arch, red curtains that part once the room has loaded, and a backdrop: your own picture, or a
  lit evening sky.

Pointing at a seat shows the same words as the plan's tooltip. Dragging looks around a little; the stage stays the
centre of the room. A click on a seat picks it on the plan (the limit, the total and the cart all work as on the plan)
and flies to it:

<img src="/img/animation-engine/seat-map/seat-view.webp" alt="The view from seat Stalls F7: the stage straight ahead, framed by the gilt arch and the parted red curtains, with the backs of the seats in front at the bottom. A line at the bottom reads The view from Stalls F7, and a Back to the room button sits on the right." width="1240" />

**Back to the room** flies back up. Picking a seat on the plan, or with **Best seats**, flies to it too (to the first of
the seats found), unless **Fly to a seat when it is picked** is off.

### Three looks

<img src="/img/animation-engine/seat-map/looks.webp" alt="Four views of the same seating plan from above. Top left, the theatre: a gilt arch with red curtains, curved stalls, a balcony with a gilt rail and boxes on both side walls. Top right, the cinema: a big screen showing a dusk sky on a dark wall, steep straight rows and small blue step lights at the row ends. Bottom left, the hall: pale walls, a wooden floor, a low platform with a lectern and a screen on the wall, flat straight rows of chairs and a gallery at the back. Bottom right, the theatre with velvet seats: every free seat deep red with a warm gold light, sold seats dark." width="1248" />

**Look** sets the room around the same seats:

- **Theatre** (the default): a proscenium with gilt, curtains that part, a painted backdrop, a **chandelier** over the
  stalls and **side boxes** on the walls by the stage. The boxes are part of the room, not seats to sell. The
  chandelier hangs where it shows from the seats, so it is hidden in the overview, where it would sit over the stage.
- **Cinema**: a big screen on a dark front wall (your **Backdrop** picture plays on it), side drapes, steep straight
  rows of deep armchairs, and a small light at each end of every row.
- **Hall**: pale walls, a wooden floor, a low platform with a lectern, a screen or banner on the wall (the
  **Backdrop**), flat straight rows of stacking chairs and pendant lights. Further sections become a gallery.

**Seats** colours the chairs: **in their price colours**, like the plan (the default), or **free seats in gold, taken
ones in the seat colour**: every seat still free is gold with a faint warm light, and every sold seat is the **Taken
seat colour** (deep red velvet by default), so the free seats stand out across the house at a glance. House seats are
darker still. The plan below keeps the price colours either way. (Before 1.0.5 this choice made every seat red and only
lit the free ones; it now paints them gold, which reads far better from the back of the house.)

**Light**: **Lit** (the default) has lamps, a stage light and soft reflections. **Flat** lights everything evenly
with plain, matte colours, like a painted model, and is lighter work on slow devices.

### The Rich finish

<img src="/img/animation-engine/seat-map/rich-house.webp" alt="The theatre with the Rich finish, seen from high at the back of the house: a carved gilt proscenium with fluted columns and a crest, a closed red velvet curtain with a swagged valance and a pool of spotlight in its middle, a row of footlights, boxes with red seats on both side walls, glowing wall lamps, a red balcony front with a gilt rail, and curved rows of gold seats on a red carpet." width="785" />

**Finish** sets how the room is made. **Simple** (the default) uses plain shaded colours and is the lightest. **Rich**
builds the room from photographed materials, with light that behaves like a real house:

- **Velvet** on the seats and the curtains, with its weave and a soft sheen; **carpet** with a pattern on the floor and
  the steps (wooden boards in the hall), a **brass nosing** on every step, **silk** on the walls.
- **Carved gilt**: the theatre's arch becomes a proscenium with fluted columns, a crest, a moulded frame and a valance
  with a gilt rope and tassels; the stage gets boards, a wooden apron and a brass lip, with footlights along its front.
- **Light**: four house lights and a wash with soft shadows, a **follow spot** from the back of the house, and a glow
  (bloom) round every lamp. When the curtain rises the house lights dim, the lamps fade and the spot moves from the
  curtain to the stage.
- The cushioned theatre seats have arms and iron standards.

Rich loads about **0.9 MB of textures** besides three.js and asks more of the graphics card, so keep it for a room that
leads the page (a theatre's booking page, a venue's home page). The textures are CC0 photographs (Poly Haven) that ship
with the element, so nothing is fetched from another site. The cinema and the hall get the materials and the light too;
the carved proscenium, the follow spot and the cushioned seats are the theatre's.

**First view** sets where the camera starts: **over the seats, close to the stage** (the default), or **from the back
of the house**, high up, framing the whole arch and every row whatever the size of the room. The camera is placed by
measuring, so a bigger room moves it further back rather than cutting off the arch or the back row.

**Curtain at the start** (theatre, with **Curtains** on): **parts when the room has loaded** (the default), or **stays
closed under a spotlight**, the way a house looks before the show; it rises as the camera flies to a picked seat, and
closes again on **Back to the room**.

<img src="/img/animation-engine/seat-map/rich-seat.webp" alt="The view from Circle D7 with the Rich finish: the carved gilt proscenium with its crest, the red velvet curtains risen to the sides, an empty stage of wooden boards under a warm light, footlights along the brass lip, and the gold velvet seat backs in front at the bottom. A line at the bottom reads The view from Circle D7, with a Back to the room button on the right." width="785" />

**The seating plan** sets where the 2D plan goes: **under the room** (the default), or **behind a "See the seating plan"
button**, so the room leads and the plan is one click away. The button sits under the room, says **Hide the seating
plan** while the plan is open, and is a real button with `aria-expanded`. The plan cannot be switched off: it is the way
to book with a keyboard or a screen reader. It shows by itself, and the button goes away, whenever the room cannot be
the way in: on a phone set to open the room with a tap, on a device without WebGL, or if the room fails to load.

<img src="/img/animation-engine/seat-map/rich-phone.webp" alt="The Rich theatre on a phone, from the back of the house: the gilt proscenium and the closed red curtain at the top, then the balcony front with its gilt rail and the curved rows of gold seats below, all inside the tall frame." width="390" />

| Option (3D room tab) | What it does |
| --- | --- |
| **Show the room in 3D** | On by default. Off: the element is the plan alone, as in 1.0.0. |
| **Look** | **Theatre**, **Cinema** or **Hall** (see above). |
| **Seats** | **In their price colours** or **Free seats in gold, taken ones in the seat colour**. |
| **Light** | **Lit** or **Flat**. |
| **Finish** | **Simple** (the default) or **Rich** (see [The Rich finish](#the-rich-finish)). With Rich, **Light** is always lit. |
| **First view** | **Over the seats, close to the stage** or **From the back of the house**. |
| **Curtain at the start** | **Parts when the room has loaded** or **Stays closed under a spotlight** (until a seat is picked). |
| **The seating plan** | **Under the room** or **Behind a "See the seating plan" button**. |
| **Chandelier**, **Side boxes** | Theatre look. On by default. |
| **On phones** | **A button opens the room** (the default: the plan shows first, and a tap on **See the room in 3D** loads it), **Show the room, like on a computer**, or **No room**. |
| **Height** | In % of the screen's height (62; at least 380 px). |
| **Curve of the rows** | 0 = straight rows; 100 = tightly curved round the stage (60). The cinema and hall keep straight rows. |
| **Backdrop** | A picture on the stage, such as the show's artwork. It covers the opening without stretching; 16:9 suits it. |
| **Curtains** | Theatre: curtains that part after loading (off: an open stage). Cinema: the drapes beside the screen. |
| **Fly to a seat when it is picked** | On by default. Off: picking only changes the seat's colour. |
| **Walls**, **Curtains and pelmet**, **Gilt trim** | The room's colours. Empty = the look's own (theatre: dark plum, red and gold; cinema: near black, wine and steel; hall: warm white, slate and brass). |
| **Taken seat colour**, **Free seat colour** | For the gold seats: deep red and gold by default. |

The 3D room is loaded only when it comes near the screen (on phones, only when asked for): about 600 KB of three.js
plus 48 KB for the room (and 0.9 MB of textures for the Rich finish), with a progress bar while it loads. Every shader is prepared before the room shows, so the
first frame does not stutter, and the room draws only while something moves.

**Where the room is left out:** on a device without WebGL the room hides itself and the plan carries on; with less
motion, the curtains are already open (or, with **Stays closed**, open at once when a seat is picked) and the camera
cuts to a seat instead of flying; in the page builder and the
Live Editor only the plan shows. The canvas is a picture with a label for screen readers, and the plan below remains
the way to book with a keyboard or a screen reader.

<img src="/img/animation-engine/seat-map/room-phone.webp" alt="The room on a phone after tapping See the room in 3D: seen from above, the stage at the top, then curved red and blue rows and the grey balcony rows, all filling the tall frame." width="326" />

*On a phone the room is seen from above, so every seat is in reach of a finger.*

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
| **Heading** and **Heading tag** | Empty = the show's name, as the Shop gives it (its **Show name**, or the one category the performances share), or the performance's title when there is none. The performance buttons show each one's **Performance label** ("Fri 9 Jan, 7:30 pm") when it has one (Seat Map 1.0.4 with Shop 1.0.15 or later; see [Seats](/extensions/shop/seats)). H2 (the default), H3 or a paragraph. |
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
