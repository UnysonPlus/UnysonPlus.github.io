---
sidebar_position: 3.5
title: "Shop Seats: Sell Theatre, Cinema and Event Seats Seat by Seat"
sidebar_label: "Seats"
description: "Sell reserved seats with the Unyson+ Shop: one product per performance, price bands, rows typed as plain text with aisles, wheelchair spaces, restricted-view and house seats, standing room, a seat limit per order, and seats that can never be sold twice."
keywords: [wordpress seat booking, reserved seating wordpress, theatre tickets wordpress, cinema seat selection, event seating plan, sell tickets wordpress, seat map]
---

# Seats

A product can sell **seat by seat**: a play, a concert, a screening, a dinner with numbered tables. Each seat
can be bought once. Visitors pick their seats on a drawn plan of the room with the
[Seat Map](/animation-engine/seat-map) element, or from the product's own seat list.

**One product is one performance.** "Hamlet, Friday 12 March, 7:30 pm" is a product; Saturday's show is
another. Put the performances of a show in one category, so a page can list them together.

<img src="/img/extensions/shop/seats-box.png" alt="The Seating plan box of a product: a tick to sell seat by seat, the price bands Premium, Standard and Circle with prices and colours, the rows typed one per line, the stage label, seats per order, standing room with its places and price, the SKU start and the tick to remove sold seats" width="1372" />

## Set up a performance

1. **Shop → Products → Add New.** Give it the show's name and date ("Hamlet – Fri 12 March, 7:30 pm"), a
   picture and a description, as for any product.
2. In the **Seating plan** box, tick **Sell this product seat by seat**, then name the performance in short:
   - **Performance label**: "Fri 12 March, 7.30pm". The Seat Map's list of performances shows it, and so does the
     cart. Empty: the product's title.
   - **Show name**: "Hamlet". It comes first on the cart line. Empty: the product's category, when it has just one,
     so a show whose performances share a category needs nothing here.

   With both, the cart, the checkout, the order and the emails read **Hamlet, Fri 12 March, 7.30pm** with the seat
   (Stalls D22) beneath. A label that already starts with the show's name is not given it twice.
3. Type the **price bands**, one per line: name, price, colour on the map.

   ```text
   Premium | 65 | #c0392b
   Standard | 45 | #2f74e6
   Circle | 30 | #8a8f98
   ```

   The first band is the one a row gets when it does not name one.
4. Type the **rows** (next section), nearest the stage first.
5. **Publish** (or **Update**). Saving makes the seats: the box then says how many it made, and lists any
   line it could not read, with its line number.

The **Prices and variants** tab no longer lists the seats; it says that they come from the Seating plan. Every
seat is still a variant underneath (its option is "Seat"), which is why the cart, the checkout and refunds need
nothing new.

## Typing the rows

One row per line: its name, then its seat numbers.

```text
section Stalls
A 1-20 gap 10 band Premium house 10-11
B 1-20 gap 10 band Premium
C 1-20 gap 10 band Premium wheelchair 3 companion 4
D 1-20 gap 10
L 1-20 gap 10 restricted 1,20
space
section Circle
A 1-12 band Circle offset 4
B 1-12 band Circle offset 4
```

| Write | What it does |
|---|---|
| `A 1-14` | Row A, seats 1 to 14, left to right. |
| `A 14-1` | Numbered from the right instead. |
| `A 1-6,9-14` | Only those numbers (seats 7 and 8 do not exist). |
| `band Premium` | The row's price band. A name with spaces goes in quotes: `band "Upper Circle"`. |
| `band Premium 5-10` | Only seats 5 to 10 are in that band; the rest keep the row's. |
| `gap 7` | An aisle after seat 7 (`gap 7,14` for two). |
| `offset 2` | Moves the row two seat widths to the right, for a narrower row or a curved room (`offset 0.5` for half a seat). |
| `restricted 1,16` | Restricted view: the map says so when the seat is pointed at. Give them a cheaper band too if you like (`band Restricted 1,16`). |
| `wheelchair 3` | A wheelchair space, with its own icon on the map. |
| `companion 4` | A companion seat beside a wheelchair space. |
| `house 9-10` | Kept back by the house: shown on the map, never sold. |
| `section Circle` | Starts a section. Its seats are named with it: "Circle A7". |
| `space` | An empty row on the map, between sections. |
| `# a note` | A comment; ignored. |

A plan can have up to 3,000 seats. Seat names must be unique in a performance: "Stalls A7" and "Circle A7" are
two seats.

## Standing room

Fill in **Standing room** with a name, how many **places** and a price. It becomes one item bought by count
("3 × Standing"). Change the number later and that many places are added or taken away; places already sold stay
sold.

## Seats per order

**Seats per order** caps what one buyer can book for this performance (0 = no limit). The Seat Map refuses to add
more. If more get in the cart another way, the cart says how many to take out and the checkout waits until they are.

## Another performance in the same room

Make the next performance's product, tick **Sell this product seat by seat**, choose the first performance in **Copy
the plan of**, and save. The rows, bands, stage label, limit, standing room and show name are copied; what was sold
is not. Each performance keeps its own **Performance label**.
Each performance keeps its own **SKU start**, so its seats get their own SKUs (`HAMLET-0313-A7`).

## Changing a plan that is already selling

Edit the rows or bands and save: the seats are made to match. A seat that already exists keeps its sales, so a
sold seat stays sold, and a price band change moves the price of every seat in it (what was already paid does
not change).

A **sold** seat that the new rows no longer have is **not** removed: the save stops and names the seats. Tick
**Remove sold seats that are no longer in the rows** and save again to remove them anyway. The order that bought one
keeps its line.

## How a seat is kept from being sold twice

- A seat is something with a stock of 1. When a buyer starts paying, the checkout **holds** their seats for the
  shop's hold time (Shop → Settings), the same hold that protects the last item of any product. A second buyer
  who reaches the checkout with the same seat is told it is taken.
- Seats are **not** held while they sit in a cart. The map reads which seats are taken every time it is asked, and
  adding a seat someone has just bought answers "Seat B7 was just taken. Please choose another."
- A **refunded** seat that goes back into stock is free again, on the map and in the shop.
- A house seat can never be bought, even through the cart directly.

No low-stock emails are sent for seated products: every sold seat would otherwise be "out of stock".

## Import / Export

The Shop's **JSON** export carries each product's seating plan (`seats`), and importing it brings the plan back
with its seats. The spreadsheet (CSV) export lists every seat as a variant row but not the plan itself, so move
seated products between sites with the JSON file.

## For developers

```php
FW_Shop_Seats::parse( $text, $bands );          // the rows as data, with errors per line
FW_Shop_Seats::plan( $product_id );             // the product's parsed plan, or null
FW_Shop_Seats::generate( $product_id, $confirm ); // make the seats; WP_Error 'fw_shop_seats_sold' lists sold seats it would remove
FW_Shop_Seats::copy( $from_id, $to_id );        // the same room for another performance
FW_Shop_Seats::map( $product_id );              // title, label, show, bands, sections, rows, seats { id, label, x, band, kind, restricted, state free|taken|house, price }
FW_Shop_Seats::names( $product_id );            // { show, label, name }: name is what a cart line says ("Hamlet, Fri 12 March, 7.30pm")
FW_Shop_Seats::add( $product_id, $seat_ids, $standing ); // into the cart, within the limit: { ok, added, taken, message }
```

Over REST (namespace `fw-shop/v1`, answers are never cached):

- `GET /seats?product=ID` → the map, plus `in_cart` (this visitor's seats) and `selling`. Public: it says which
  seats are free, never who bought one.
- `POST /seats/add` with `product`, `seats` (variant ids) and `standing` (a count) → `{ ok, added, taken, message,
  count, cart_url }`. A logged-in browser sends `X-WP-Nonce` (see [Developers](./developers.md)).

The map's `label` (the Performance label, or the title) is what a performance picker should show, and `show` the
show's name (since Shop 1.0.15).

The settings live in the product's `seats` meta: `{ on, show, label, layout, bands [{ key, name, price, color }], stage, limit,
standing { name, count, price }, prefix, built }`.

## Limits

- One price per seat: ticket types such as adult and concession are not part of seats yet.
- No booking fees per seat; use the Shop's delivery or tax settings, or put the fee in the price.
- Seats are not held in the cart (see above); a buyer who waits a long time may find a seat gone at checkout.
