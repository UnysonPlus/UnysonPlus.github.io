---
sidebar_label: "Starter Sites"
sidebar_position: 2
title: "Starter Sites: import and export a whole site"
description: "Put a whole Unyson+ website in one .zip (pages, look, header and footer, menus, forms and photos) and import it on another site, without overwriting anything. Every import can be undone."
keywords: [wordpress starter site, import wordpress template, demo import, export wordpress site design, unyson demo content]
---

# Starter Sites: Import / Export

A **Starter Site** is a whole website in one `.zip`: its pages, its look, the header and footer, menus, forms and
photos. Import one to start a site from something finished, or export a site you made to use it again somewhere else.

It is free and needs no key or account. What you import becomes ordinary pages, settings and photos on your site, yours
to change.

**Where:** Unyson+ → Template Library → **Starter Sites: Import / Export**. (The Template Library extension must be
active.)

## Free Starter Sites to download

Finished websites, free to download and use, are at **[templates.unysonplus.com](https://templates.unysonplus.com/)**.
Each one has three buttons:

- **Live preview** opens the whole site, every page, as a visitor sees it.
- **See the editor** shows what you get behind it, before you install anything:
  - **Live Editor**: a short silent clip. A word on the home page is double-clicked and retyped, then the page is shown
    at phone size. The button in the corner pauses it.
  - **Page builder**: the same home page open in WordPress. Scroll down to see every section and element.
- **Download** gives you the `.zip` to import with the steps below.

<img src="/img/extensions/template-library/see-the-editor.png" alt="The See the editor window: a template's home page open in the Live Editor, with one word of the headline retyped" width="1124" />

Everything in the clip and the picture is the template itself, opened in the free plugin. Each template lists the
Unyson+ version it needs.

## Import a Starter Site

1. Open the screen and choose the `.zip`, or drop it on the box. Large files are fine: they are sent in small pieces,
   so your host's upload limit does not apply.
2. You see what is inside. **Nothing has changed yet.**
3. Choose how to bring it in:

   | | Add to this site | Start fresh |
   |---|---|---|
   | For | a site you already have | a new site |
   | New pages | drafts, to look over first | live straight away |
   | Home page | stays | the Starter Site's |
   | Menus | added; they fill only an empty menu place | added, and put in their places |
   | Look, header and footer | stay, unless you tick them | the Starter Site's |
   | WordPress's "Hello world!" and "Sample Page" | stay | go to the Trash, if nobody edited them |

4. Tick the pages and parts you want, and click **Import**. Keep the page open while it works; most take under a minute.

<img src="/img/extensions/template-library/starter-sites-import.png" alt="Choosing what to import from a Starter Site" width="1108" />

### What happens to what you already have

- **Your pages are never overwritten.** If you already have an *About* page, the new one is added beside it with its own
  address.
- **Photos are added to your Media Library**, only the ones your choices use, with their alt text and captions.
- **Links are put right.** Links between the imported pages, menu links, buttons and pictures all point to your site.
- **The look and the header and footer change your whole site**, not only the new pages. That is why they are not ticked
  when you add to a site.
- **The logo and site icon come with the header.** When the Starter Site has them, they also become WordPress's own
  Custom Logo and Site Icon (the picture in the browser tab), the same as saving them in Theme Settings. Undo puts
  back what you had.
- **Contact forms send to you**: a form that had a recipient comes in without one, so it uses your site's admin email.
- **Theme Builder layouts** come in switched off (unless you start fresh), so your header does not change by surprise.
- **Booking forms bring what they book.** When a page's form takes bookings, the rooms, courts or services it offers
  come with it, with their opening hours, slot lengths, prices, extras and rules, and the form offers the new ones. See
  [Booking forms](#booking-forms) below.
- **A shop comes with its products.** When the site you export from has a [Shop](/extensions/shop), its products,
  categories, add-ons and shop settings come along, and the shop pages on the new site show them. See [A shop](#a-shop)
  below.
- **Forms that take money keep their currency.** See [Forms that take payments](#forms-that-take-payments) below.

### If it needs an extension

When a Starter Site uses an extension that is installed but off, the screen offers to turn it on. One that is not
installed is named, with a link to the Extensions page. You can import without it; the elements it provides stay empty
until you add it.

### Booking forms

A Starter Site made with the [Bookings](/extensions/bookings) extension carries the things its forms book (Bookings →
Bookables): a padel and a tennis court, three rooms, a therapist. Each comes in with its settings: how it is booked (by
the night or by time slot), how many can be booked at once, the opening hours and slot length, the prices, seasons and
extras, the reminder notes and the cancellation rules. The booking field on the imported page then offers the new ones,
so the form takes bookings at once.

- **Bookings is turned on for you.** The Starter Site lists Bookings among the extensions it needs, so the screen offers
  to turn it on (ticked). Leave it ticked: without Bookings the bookables are left out and the booking field shows nothing.
- **Two things stay with the site they came from:** the email address booking notices went to (they go to your admin
  email until you set one), and the calendars imported from other booking sites (add your own under the bookable's
  **Sync with other booking sites**).
- **The currency is your site's own**, set in Forms → Settings → Payments. A Starter Site made in pounds shows dollars on
  a site set to dollars: change it there if needed.
- **Only what the forms offer comes along.** A bookable no form on the exported pages uses stays behind.
- **Bookings themselves never travel**, only what can be booked. To move bookings between sites, use
  [Bookings → Import / Export](/extensions/bookings/import).
- **Undo removes them** with the pages.

This needs Template Library 1.1.17 and Bookings 1.0.6 or later, on the site you export from and on the one you import
into. A Starter Site exported before then holds no bookables, so export it again.

### A shop

A Starter Site exported from a site with the [Shop](/extensions/shop) extension carries the whole catalog, so a bakery
or takeaway template arrives ready to sell:

- **Every product**, with its variants, prices, sale prices, stock, pictures, extra fields and downloads.
- **The categories.** A Products element that shows one category (say "Buns") shows the same category on the new site:
  it is matched by its name in the address (`buns`), not by its number, which is different on every site.
- **The products of a Product Form and a Product Builder.** A [Product Form](/extensions/shop/product-form) and a
  [Product Builder](/extensions/shop/product-builder) point at the imported products on the new site, also when one
  came in under a new address because the site already had a product there. (The Product Builder needs Shop 1.0.17 or
  later on both sites: before it, an imported builder pointed at the old site's product and showed nothing.)
- **The [add-ons](/extensions/shop/add-ons)**, with their pictures and their stock links: a "Box of 6" still draws its
  flavours from the single buns' stock.
- **The shop settings**: the currency, the button, units, the low-stock level, how long a cart holds stock, and the
  template's own Cart and Checkout pages (they are among the pages you import, so keep them ticked).
- **The delivery zones**, when your site has none yet. Zones you already set are kept as they are.
- **The currency**, set in Payments: a template made in pounds shows pounds. On a site that already has products,
  your currency stays.
- **The bank-transfer method**, with its label and instructions, when the template took payments that way and your
  site has no payment method switched on yet. Card and PayPal keys never travel: set those up yourself.
- **The order the products show in**, the same as on the site they came from.

What happens on your site:

- **Shop is turned on for you**, and **Payments** too when the template was selling. A selling shop needs a way to
  take payments: when none is switched on after the import (the template carried no bank transfer, or your site
  already had a shop), it ends with a reminder to set one up under Payments before the first order.
- **The shop's emails stay behind.** The addresses that received orders, enquiries and low-stock notices are not in the
  file, so those notices go to your admin email until you set your own in Shop → Settings.
- **Orders never travel**, only what is for sale. To move products alone between sites, use
  [Shop → Import / Export](/extensions/shop/import-export).
- **Products are added**, next to any you already have, never over them. A product whose address (`classic-bun`) is
  already taken on your site comes in as `classic-bun-2`, and the template's add-ons draw on its own copy's stock.
- **A site that already has products keeps its shop settings** (its currency, pages and rules): only the products,
  categories and add-ons come in. The template's settings are used on a site with no products yet.
- **Undo removes them**: the products and categories it added go, and the shop and Payments settings go back to what
  they were, unless you have changed them since.

This needs Template Library 1.1.18 and Shop 1.0.5 or later, on the site you export from and on the one you import into.

### Forms that take payments

When a page in the Starter Site has a form that takes money (a donation form, an order form, a deposit), the Starter
Site carries the [form currency](/extensions/forms#prices-totals-and-payments) from Forms Settings → Payments. A charity template made in
pounds then shows £3, £8 and £15 on its donation buttons on the new site, not $3, $8 and $15.

- **It is set only on a site that has taken no form payments yet.** A site that has already taken payments through its
  forms keeps its own currency. The preview says so before you import ("this site keeps USD…"), and the import ends with
  a note: change it yourself in Forms Settings → Payments if the template's forms should use the template's currency.
- **A form "takes money"** when its **Take payment** action is on, or it has a Product, Amount or Calculated field. That
  includes a saved form from the forms library placed on one of the pages. Without such a form, the currency is left out.
- **Only the currency travels.** Payment keys, coupons and the payments themselves stay with the site they came from.
  The decimals and the currency sign follow the currency (no decimals for yen, for instance).
- **Undo** puts your old currency back, unless you have changed it since the import.

This needs Forms 2.1.3 or later, on the site you export from and on the one you import into.

### For developers: add your extension's data

Any extension can carry its own data in a Starter Site, the way the Shop does, with the `fw_starter_site_parts` filter.
Its export callback returns what to pack (page ids become keys through `$ctx['page']`, and media URLs and term ids travel
as tokens), its import callback creates it after the pages and returns what it added, so Undo can remove it. The full
contract is in the kit's `docs/extensions/template-library.md` and in the docblock of
`FW_Template_Library_Package::data_parts()`.

### If it needs an element

Some elements are [downloads](/page-builder/shortcodes-library#elements-you-can-download). When the pages use one your
site doesn't have, the screen names it with its size, and the import downloads it from the Shortcodes Library before it
adds the pages. This works with every Starter Site, also ones exported earlier, because the pages themselves are read. If
a download fails, the import goes on and names the element, so you can install it from the Library afterwards: the page
shows it as soon as it is there.

## Undo an import

Click **Undo this import** right after it, or **Undo** beside it under **Past imports** (the last 10 are kept).

- The pages, menus, forms, bookables and photos it added are removed.
- Your Theme Settings, home page and menu places go back to what they were.
- **Anything you changed since is kept**: a page you edited goes to the Trash instead of being deleted, a setting you
  changed stays, and a photo used somewhere else stays. The screen tells you what it kept.
- Extensions it turned on stay on, and elements it downloaded stay.

## Export this site

1. Give it a name and, if you like, a short description.
2. Tick the pages. The look, header and footer, and menus are ticked already; tick **Sample posts** to add the newest 50
   posts of each kind.
3. Click **Export**. The `.zip` downloads, and the screen lists anything worth knowing.

<img src="/img/extensions/template-library/starter-sites-export.png" alt="Choosing what to export" width="1108" />

The forms and snippets your pages use, the bookables their booking forms offer, the shop's products (when the site has a [Shop](#a-shop)), and every photo, video and sound they
show, come along by themselves. So do the
frames of an [Image Sequence](/animation-engine/image-sequence), both the main `.zip` and the one for phones, as long as every file in
the `.zip` is a picture (up to 600 pictures, 8 MB each and 250 MB in all). This needs Template Library 1.1.15 or later,
on the site you export from and on the one you import into; an older version refuses a file that holds frames.

A file that cannot travel is never dropped in silence: the list after the export names it and says why.

### What is never in the file

- Analytics ids, custom scripts, performance and maintenance settings.
- Form entries, who receives them, and the keys of services a form sends to.
- Users, comments, orders, bookings and plugin settings.
- **A child theme's own CSS and files**, and uploaded fonts. If your design lives in a child theme, move it to Theme
  Settings → Custom CSS before you export.
- Kinetic Scene, Lottie and Rive files. Upload those again on the new site.
- Other files your pages link to, such as a PDF or a `.zip` of anything but pictures. The export names each one: upload
  it on the new site and set the link again.

Want to move a whole site as it is, with everything? That is a
[site migration](../site-migration.md), not a Starter Site.

## Is a Starter Site safe to import?

A Starter Site holds **data only**: lists of pages and settings, and photos, videos and sounds. It cannot hold a plugin, a theme or a PHP
file, and one that tries is refused before anything is read from it. SVG pictures are cleaned of scripts. A `.zip` of
animation frames is looked into first, and left out unless every file in it really is a picture.

A page can still contain custom code someone added to it (a Code Block, for example). The preview says so when it does:
import that one only if you trust where it came from.

## With the AI Assistant

An assistant connected to your site can do the same: *"export this site as a starter site"*, *"import this starter site
and show me what's in it first"*, *"undo that import"*. It always tells you what is inside, and waits for your yes,
before it changes anything.

## Requirements

The Unyson+ plugin with the Template Library extension, and PHP's zip extension (nearly every host has it). The look,
header and footer also need the Unyson+ theme or a child of it; without it, pages, menus, forms and photos still import.
