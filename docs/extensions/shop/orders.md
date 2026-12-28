---
sidebar_position: 6
title: "Manage Orders in WordPress: Packing Slips, Invoices, Tracking and Refunds"
sidebar_label: "Orders"
description: "Run the orders of the Unyson+ Shop: the To do list, an order's screen with what to do next, marking a bank transfer as paid, packing, sending with a tracking number, cancelling, refunds through Payments, printable packing slips and invoices, and the history of every change."
keywords: [wordpress order management, wordpress packing slip, print packing slips wordpress, wordpress order invoice, mark order as shipped wordpress, tracking number email wordpress, bank transfer order paid, wordpress refunds, order status wordpress, unyson shop orders]
---

# Orders

**Shop → Orders** lists the orders. It opens on **To do**: orders that are paid and need packing or sending,
and orders still waiting for a bank transfer. The red number next to Shop and Orders counts the paid orders
to send.

<img src="/img/extensions/shop/orders.png" alt="The Orders list: tabs To do, All, Waiting for payment, Paid to pack, Packed, Shipped, Completed and Cancelled with counts, a search box, and eight orders with their number, customer, status, total, way of paying, delivery and date" width="1672" />

- Search by order number, name, email or phone.
- A checkout that was started but never paid is not an order yet and is not listed; it is cancelled by
  itself after the hold time, and its items are offered again.

## Statuses

| Status | Means | Next |
| --- | --- | --- |
| **Waiting for payment** | Placed with bank transfer or a counter payment; the items are set aside | Mark as paid when the money arrives |
| **Paid, to pack** | Paid; the receipt was sent | Mark as packed, or as sent |
| **Packed** | Ready to leave | Mark as sent |
| **Shipped** | On its way; the buyer was emailed | Mark as completed |
| **Completed** | Done. An order with nothing to ship (downloads, services) becomes completed as soon as it is paid. | |
| **Cancelled** | Its items went back into stock and its downloads stopped | |
| **Refunded** | All the money was returned | |

## One order

<img src="/img/extensions/shop/order.png" alt="An order's screen: What to do next with Mark as sent, Mark as packed and Cancel the order and a tracking box, then the items and sums; on the right the customer, the delivery address and way, and the payment with a link to it" width="1240" />

**What to do next** says what the order needs and offers only the buttons that make sense now.

- **The money arrived: mark as paid** (bank transfer): records the payment in Payments too, sends the receipt
  and takes the order on.
- **Mark as sent**: type the tracking number (or link) first; it goes in the email to the buyer.
- **Cancel the order**: puts the items back in stock. For an order that was already paid, cancelling does
  **not** return the money: refund it in the **Refund** panel on the same screen.
- **Refund all or part of it** jumps to the Refund panel below.

### Refunds

The **Refund** panel, under the items, appears on every paid order that still has money to give back.

1. **Refund now**: for each item, how many to refund. The table shows how many were bought and how many were
   refunded already, so the same bun is never refunded twice.
2. **Refund the delivery too**: ticks in what is left of the delivery charge.
3. **Amount to refund** fills in by itself: each item's share of the order after its discount, the delivery,
   and the tax when it was added on top of the prices. Change it when you agree a different sum with the buyer
   (a goodwill refund with no items picked is fine). It can never be more than what is left to refund.
4. **Put these items back in stock**: ticked by itself while the order has not been sent; for an order already
   sent, tick it only when the items came back in a state to sell again. Add-ons picked with an item go back too.
5. **Reason**: optional; it goes into the buyer's email and the order's history.
6. How the money goes back:
   - When the payment provider can return money (cards and wallets through Stripe, PayPal, Mollie and the other
     online providers), choose **Send it back through &lt;provider&gt; now**, or **Only record it** when you
     already returned it another way.
   - A bank transfer or a payment at a counter cannot be returned from the site: send the money yourself, then
     **Record the refund**.

Afterwards:

- The buyer gets a **Refund** email with the amount, what it was for and the reason.
- The panel lists every refund made there: the amount, the items, the reason, when, by whom, how the money went
  back and whether the items were put back in stock. The history gets the same line.
- A refund of everything marks the order **Refunded** and stops its downloads. A download refunded on its own
  stops working too.
- Cancelling an order later puts back only what a refund has not already put back.

A refund made in **Payments** itself (or reported by the provider, for one made in its own dashboard) still
reaches the order: the refunded amount and the status change, but the order cannot know which items it was for.
Refund from the order when you can.

The right-hand side shows the customer (with how many orders came from the same email, and their account if
they have one), the delivery address and way, the buyer's note, and how it was paid.

### History

<img src="/img/extensions/shop/order-history.png" alt="The history of a completed order, newest first: Completed, Email sent On its way, Shipped with the tracking number, Packed, Email sent Receipt, Paid Transfer received, Order placed, and a box to add a note" width="826" />

Every change, every email sent and every note, with when and who. **Add note** writes a note only you see.

## Packing slips and invoices

### Packing slips

A packing slip is the sheet whoever packs the parcel works from: the address to send it to, and what goes in it.
It shows no prices, so it can go in the box.

<img src="/img/extensions/shop/packing-slip.png" alt="A packing slip for order S-1002: the shop logo, Packing slip, the order date and delivery way, Send to with the buyer's name, address and phone, From with the shop's name and return address, a list with a tick box, the item, its options and add-ons, SKU and quantity (Linen shirt Blue / M, Extras: Gift wrap, 1 refunded: do not pack it; Canvas tote), 2 items in the parcel, a line about one download sent by email, the buyer's note and a thank-you line" width="800" />

- **One order:** open the order and click **Print the packing slip** in its **Papers** panel.
- **Several orders:** in **Shop → Orders**, tick the orders (the box in the header ticks the whole page) and click
  **Print packing slips**. Each order gets its own page, oldest first, so one print run gives one sheet per parcel.

The slip opens in a new tab with a **Print or save as PDF** button (your browser's own print window, where you can
also choose *Save as PDF*). On screen it is a card; printed, each order starts on a new page.

What a slip shows:

- the shop's logo (the site logo from the Customizer), the order number, when it was ordered, the delivery way and
  the tracking number once there is one;
- **Send to**: the buyer's name, address and phone;
- **From**: the shop's name and the return address (see the settings below);
- every physical item with its options, its add-ons (without their prices), SKU and quantity, and a box to tick as
  it goes in. Items refunded on the order are taken off the quantity with a "refunded: do not pack it" line, and the
  total at the foot counts only what goes in the parcel;
- a line when the order also has downloads or services (they are sent by email, not packed);
- the buyer's note, and your note at the bottom.

The button shows on orders with something to deliver. Only people who can run the shop can open a slip.

**Settings** (Shop → Settings → **Packing slips**, shown once the shop sells):

| Setting | What it does |
| --- | --- |
| **Return address** | Printed under "From". Empty: the seller address from Payments → Tax and invoices, when there is one. |
| **Note at the bottom** | A thank-you, or how to send something back. Empty: no note. |

The name under "From" is the seller name from Payments → Tax and invoices, or the site title.

### Invoices

Invoices are made by **Payments**, not by the Shop, so the whole site has one numbered sequence (shop orders,
memberships, bookings and form payments alike). Switch them on in **Payments → Tax and invoices**. From then on
every paid order gets a numbered invoice the moment its payment arrives, and every refund a credit note.
[How invoices work →](/extensions/payments)

<img src="/img/extensions/shop/order-papers.png" alt="The Papers panel of an order: a Print the packing slip button, then Invoice INV-00001, $115.00, December 28, 2026, and a line saying the buyer gets the invoice link in their emails and on their order page" width="264" />

The order's **Papers** panel lists them: the invoice and any credit notes, with their amounts and dates. Each opens
on its own page, ready to print or save as a PDF. The buyer already has the invoice link in their receipt email and
on their order page.

What the panel says when there is no invoice:

| It says | Why, and what to do |
| --- | --- |
| **Make the invoice** button | The order was paid before invoices were switched on. The button gives it the next invoice number, dated today, and writes "Invoice made" in the history. A refund made before that gets no credit note. |
| Invoices are off | Payments is not making invoices. The link goes to Payments → Tax and invoices. |
| The invoice is made when the payment arrives | The order is waiting for its payment (a bank transfer, for example). |
| No invoice: there was nothing to pay | A free order, or a code that covered it all. |

## What an order keeps

An order keeps a copy of what was bought: each product's name, its options, SKU and price at the time. Renaming
a product, changing its price or deleting it never changes an order already placed.

Orders are kept when the shop goes back to catalog mode or the extension is switched off.

## Limits of this version

- No editing of an order's lines after it is placed.
- No bulk actions on the list other than printing packing slips (no bulk status changes yet).
- Packing slips have one layout; the logo, return address and note are the parts you set.

See the [roadmap](/extensions/shop/roadmap) for what comes next.
