---
sidebar_position: 9
title: "Shop Developer Reference: Products, Variants, Stock and Hooks"
sidebar_label: "For developers"
description: "The Unyson+ Shop API for developers: read and write products and variants, change stock with a logged reason, hold stock while a customer pays, grant protected downloads, read enquiries, render cards and grids, and the filters and actions the shop fires."
keywords: [wordpress shop api, product variants api, stock api, shop hooks, unyson shop developer, product query]
---

# For developers

Guard code that talks to Shop with `class_exists( 'FW_Shop_Products' )`: the extension may not be active.

| Class | What it owns |
| --- | --- |
| `FW_Shop_Products` | The post type `fw_product`, taxonomies `fw_product_cat` and `fw_product_tag`, one product as a whole |
| `FW_Shop_Variants` | What can be bought: price, sale price, SKU, stock, picture per combination |
| `FW_Shop_Stock` | Every change to a stock number, the history, holds |
| `FW_Shop_Files` | Protected downloads and the right to them |
| `FW_Shop_Fields` | Extra fields from Custom Fields |
| `FW_Shop_Catalog_Mode` | Price visibility, the product button, enquiries |
| `FW_Shop_Render` | Cards, grids, the product page |
| `FW_Shop_Settings` | The option `fw_ext_shop`, and money |
| `FW_Shop_Import_Export` | The spreadsheet and the Shop file |

## Every product has at least one variant

A product without options has exactly one variant, with no attributes. Price, SKU, stock and picture are
always on a variant, so there is no "simple or variable" branch.

```php
$p = FW_Shop_Products::get( $id );
// id, title, slug, url, status, excerpt, content, image_id, gallery[], type, featured,
// options [ { name, values[], style, colors{} } ], variants[], has_options,
// price_min, price_max, on_sale, in_stock, manage_stock, backorders, low_stock,
// weight, length, width, height, sale_from, sale_to, price_hidden,
// files[], download_limit, download_days, categories[], tags[]

foreach ( $p['variants'] as $v ) {
    // id, attrs { Size: 'M' }, label 'M / Red', sku, price, sale_price, current, on_sale,
    // stock, available (null = not counted), status in|low|out|backorder, image_id, weight, enabled
}
$first = FW_Shop_Products::default_variant( $p );   // the first one a customer can pick
```

## Write a product

```php
// One price:
$id = FW_Shop_Products::create( array(
    'title' => 'Ceramic mug', 'excerpt' => 'Holds 350 ml.', 'content' => 'Made in small batches.',
    'price' => 24, 'sku' => 'MUG-1', 'stock' => 20, 'manage_stock' => true,
    'categories' => array( 'Kitchen' ), 'tags' => array( 'gift' ), 'image_id' => 123,
) );

// With options:
$id = FW_Shop_Products::create( array(
    'title'    => 'T-shirt',
    'options'  => array(
        array( 'name' => 'Size', 'values' => array( 'S', 'M' ), 'style' => 'buttons' ),
        array( 'name' => 'Colour', 'values' => array( 'Red', 'Blue' ), 'style' => 'swatch',
               'colors' => array( 'Red' => '#c8463c', 'Blue' => '#3f6fb5' ) ),
    ),
    'variants' => array(
        array( 'attrs' => array( 'Size' => 'S', 'Colour' => 'Red' ), 'price' => 28, 'sku' => 'TEE-S-RED', 'stock' => 5 ),
        // … one per combination: FW_Shop_Variants::combinations( $options ) lists them
    ),
) );

FW_Shop_Products::save( $id, array( 'price_hidden' => true ) );   // only the keys given are touched
```

`variants` makes the product's variants exactly what you pass: missing ones are deleted. To change one thing
on a product with options, read its variants, change the row and pass them all back.

## Find products

```php
$q = FW_Shop_Products::query( array(
    'category' => 'kitchen',      // slug, id or an array
    'featured' => true,
    'on_sale'  => true,
    'in_stock' => true,
    'orderby'  => 'price',        // menu | date | title | price | price-desc | rand
    'per_page' => 12,
) );                               // a WP_Query

$id = FW_Shop_Products::find_by_handle( 'ceramic-mug' );
$v  = FW_Shop_Variants::by_sku( 'MUG-1' );
$v  = FW_Shop_Variants::find( $id, array( 'Size' => 'M', 'Colour' => 'Red' ) );
```

For your own `WP_Query`, sort and filter on the mirrored meta: `_fw_shop_price`, `_fw_shop_max_price`,
`_fw_shop_on_sale` (`1`/`0`), `_fw_shop_stock_status` (`instock`/`outofstock`), `_fw_shop_featured`,
`_fw_shop_sku`.

## Stock

Never write a stock number yourself. These log the change, send the low-stock email and keep lists right.

```php
FW_Shop_Stock::change( $variant_id, -2, 'sale', '', 'S-1042' );           // 2 sold on order S-1042
FW_Shop_Stock::set( $variant_id, 40, 'restock', 'Delivery from the supplier' );

// While a customer pays:
$ok = FW_Shop_Stock::hold( $variant_id, 2, $token );   // true, or WP_Error "Only 1 is left."
FW_Shop_Stock::commit( $token, 'S-1042' );             // paid: the hold becomes a sale (safe to call twice)
FW_Shop_Stock::release( $token );                      // gave up

$can  = FW_Shop_Stock::can_buy( $variant, $qty );      // true or WP_Error with words for the customer
$rows = FW_Shop_Stock::history( array( 'variant_id' => $variant_id ) );
```

Reasons: `first`, `restock`, `adjust`, `damaged`, `returned`, `sale`, `refund`, `import`, `pos`, or your own.

## Downloads

```php
$token = FW_Shop_Files::grant( $product_id, array( 'email' => 'a@b.c', 'ref' => 'S-1042' ) );
foreach ( FW_Shop_Files::links( $token ) as $l ) { /* $l['name'], $l['url'] */ }
FW_Shop_Files::revoke( $token );   // after a refund
```

## Show products

```php
echo FW_Shop_Render::grid( array( 'category' => 'kitchen', 'per_page' => 6, 'columns' => 3 ) );
echo FW_Shop_Render::card( $p, array( 'heading_tag' => 'h2', 'show_category' => true ) );
echo FW_Shop_Render::card( $p, array( 'add_button' => true ) );   // + "Add to cart" / "Choose options" (add_label, options_label)
echo FW_Shop_Render::grid_open( 4, 2 );        // a grid's opening tag: 4 in a row, 2 on phones (close it with </div>)
echo FW_Shop_Render::card_button( $p );        // just that button ('' when not selling, price hidden or out of stock)
echo FW_Shop_Render::price_html( $p );          // respects hidden prices
echo FW_Shop_Render::single( $p );              // pictures + name, price, options, stock, the button
echo FW_Shop_Render::specs( $p['id'] );         // extra fields, weight and size
```

The element is `[shop_products show="featured" columns="4" count="4"]`.

**Templates.** A theme overrides the two views by copying them to
`framework-customizations/extensions/shop/views/single.php` and `archive.php`, or by having its own
`single-fw_product.php` / `archive-fw_product.php`.

## Catalog mode and enquiries

```php
FW_Shop_Settings::selling();                         // true once "Start selling online" was clicked
FW_Shop_Catalog_Mode::shows_price( $p );             // for the current visitor
FW_Shop_Catalog_Mode::button( $p );                  // { type: enquiry|link|none, label, url }
$id = FW_Shop_Catalog_Mode::enquire( array( 'product' => $p['id'], 'variant' => $v['id'], 'qty' => 3,
    'name' => 'Ana', 'email' => 'ana@example.com', 'message' => '…' ) );
$rows = FW_Shop_Catalog_Mode::query( array( 'status' => 'new' ) );
```

REST: `POST /wp-json/fw-shop/v1/enquiry` with `product`, `variant`, `qty`, `name`, `email`, `phone`, `message`
→ `{ ok, message }`. Public, rate limited.

## Selling

Selling is layered like the rest of the shop. **The shop holds no payment code**: the checkout asks the shared
Payments extension for the money and listens to what it reports.

| Class | Owns |
| --- | --- |
| `FW_Shop_Cart` | A visitor's cart: one line per variant (and per set of add-on picks) with its quantity, and a coupon code, never a price |
| `FW_Shop_Addons` | Add-on groups: cleaning them, pricing a set of picks, the stock they need |
| `FW_Shop_Shipping` | Delivery zones and what delivery costs |
| `FW_Shop_Checkout` | Cart → order → payment, and what follows a payment |
| `FW_Shop_Orders` | Orders, their lines (a copy of what was bought) and their history; the only place a status changes |
| `FW_Shop_Emails` | The emails, one per status |
| `FW_Shop_Pages` / `FW_Shop_Rest` | The cart, checkout and order pages, and the API that redraws them |

```php
FW_Shop_Checkout::start_selling();                    // switch Payments on, make the two pages, selling = 1
FW_Shop_Cart::add( $variant_id, 2 );                  // true | WP_Error ("Only 3 are left.")
FW_Shop_Cart::set_coupon( 'WELCOME10' );              // a code from Payments → Coupons
$c = FW_Shop_Cart::contents();                        // { lines, count, subtotal, weight, needs_shipping, coupon, notices }
$t = FW_Shop_Cart::totals( $c, array( 'address' => array( 'country' => 'PH', 'postcode' => '1203' ), 'shipping_method' => '0-std' ) );
// { subtotal, discount, methods, shipping, shipping_label, tax, tax_label, tax_included, total, currency, … }

$r = FW_Shop_Checkout::place( array(
    'email' => 'ana@example.com', 'name' => 'Ana Cruz',
    'address' => array( 'line1' => '12 Mabini St', 'city' => 'Manila', 'postcode' => '1203', 'country' => 'PH' ),
    'shipping_method' => '0-std', 'payment' => 'offline:offline',
) );
// WP_Error (code = the field: email, name, country, line1, city, shipping, payment, terms, cart, stock, coupon)
// or { order, status: redirect|on_hold|paid, redirect?, instructions? }

FW_Shop_Orders::get_by_number( 'S-1001' );            // with items, needs_ship
FW_Shop_Orders::query( array( 'status' => 'open' ) ); // paid + packed + on_hold
FW_Shop_Orders::move( $id, array( 'paid' ), 'packed', 'note' );   // true only for the call that changed it
FW_Shop_Shipping::methods_for( $address, $c );        // [ { id, label, cost } ], cheapest first, or WP_Error
```

**How an order follows its payment.** The charge is made with source `shop`, source_id = the order id and
reference = the order number. Then `unysonplus_payments_waiting` → **on_hold** (stock taken),
`_paid` → **paid** (stock taken once, cart emptied, downloads granted; an order with nothing to ship goes on to
**completed**), `_failed` / `_cancelled` → **cancelled** (stock and downloads back), `_refunded` → the refunded
amount, and **refunded** when it is everything. A payment that arrives after an order was cancelled still
marks it paid: money received is never ignored.

**Refunds** (`FW_Shop_Refunds`, 1.0.9):

```php
FW_Shop_Refunds::make( $order_id, array(
    'items'    => array( 812 => 1 ),   // order item id => quantity
    'shipping' => true,                // the delivery left, or an amount
    'amount'   => null,                // null = suggest(); never more than left()
    'restock'  => true,                // items and their add-ons back into stock ('returned')
    'reason'   => 'Arrived damaged',
    'online'   => true,                // through the provider when it can; false = only record it
) );                                   // true or WP_Error
FW_Shop_Refunds::suggest( $order, array( 812 => 1 ), true );   // what that is worth
FW_Shop_Refunds::left( $order );          // money still refundable
FW_Shop_Refunds::shipping_left( $order ); // delivery not refunded yet
FW_Shop_Refunds::refunded_qty( $order );  // item id => quantity refunded
```

The money moves through `FW_Payments::refund()` when the order has a payment record; an order marked as paid
by hand is updated directly. Each refund is kept in the order's meta `refunds` (`at`, `by`, `amount`, `items`,
`shipping`, `restock`, `reason`, `how` online|recorded) and what went back into stock in `restocked`.
While `unysonplus_shop_order_refund` runs, `FW_Shop_Refunds::$current` holds the items, delivery and reason
(null for a refund made in Payments).

**Statuses:** `pending` (checkout started, not listed) · `on_hold` · `paid` · `packed` · `shipped` ·
`completed` · `cancelled` · `refunded`.

**REST** (`/wp-json/fw-shop/v1/`, open while the shop sells, `403` otherwise). A logged-in browser sends
`X-WP-Nonce`; get one from `admin-ajax.php?action=fw_shop_nonce` (pages may be cached).

| Route | Body | Answer |
| --- | --- | --- |
| `GET cart` | `mini=1` for the header's small cart | `{ count, html }`, or `{ count, mini }` with `mini=1` |
| `POST cart/add` | `variant`, `qty`, `addons` | `{ ok, message, count, line, cart_url, price, total, addons }` (`line`: the cart line's key) |
| `POST cart/price` | `variant`, `qty`, `addons`, `partial` | `{ ok, price, total, price_html, total_html, addons }` or `{ ok: false, message }`; adds nothing. With `partial: 1` it prices picks that are not finished yet (no "choose at least" check; stock is still checked) and adds `receipt: [ { label, qty, price_html } ]` |
| `POST cart/set` | `line` (or `variant`), `qty` (0 removes), `mini` | `{ ok, message, count, html }` (`mini` instead of `html` when `mini` is sent) |
| `POST cart/coupon` | `code` (`''` removes) | `{ ok, message, count, html }` |
| `POST checkout/quote` | `address`, `shipping_method`, `payment`, `email` | `{ choices, summary, count }` |
| `POST checkout` | the checkout form | `{ ok, status, number, redirect }` or `{ ok: false, message, field }` |

The `html`, `choices` and `summary` are the pages' own renderings, so a redraw can never differ from the page.

**Shortcodes:** `[shop_cart]`, `[shop_checkout]` (builder elements; the checkout page also shows an order when
the address has `?fw_order=NUMBER&key=KEY`), `[shop_cart_link]` (Cart and the count).

**Header element:** `FW_Shop_Header_Cart` registers `shop_header_cart` with the theme's `unysonplus_hf_elements`
filter (settings `cart_icon`, `cart_label`, `cart_count` = `items` / `always` / `never`, `cart_open` = `panel` /
`link`, `cart_title`) and renders on `unysonplus_render_hf_element_shop_header_cart`. Its panel is
`FW_Shop_Pages::mini_cart_inner()`, fetched with `GET cart?mini=1` when it opens. Every count on the page
(`[data-fw-shop-count]`, which also gets `data-n`) is set by the script after any cart call, and the script fires
the `fw-shop-cart-changed` event on `document` (`detail.count`), which an open small cart answers by reading the
cart again. Classes: `.fw-shop-hcart`, `__btn`, `__count`, `__panel`; the panel's content `.fw-shop-mini`.

### Adding to the cart from your own element: `window.fwShopCart`

*Shop 1.0.16 or later.* The Shop's script (`shop.js`, on every page that shows a product or a Shop element) offers
one cart for any element that sells, so a custom element adds, counts and flies to the cart exactly as the Shop's own
and the Library's selling elements do (Product Stage, Product Wall, Product Arc, Book Shelf, Menu Book, Weigh Scale,
Seat Map). It asks for the REST key itself, so a cached page still works.

```js
var cart = window.fwShopCart;
if (!cart) { location.href = productUrl; return; } // an older Shop: send the visitor to the product
cart.add({ variant: 12, qty: 1 }, { from: myElement, fly: myElement.querySelector('img'), open: true })
	.then(function (j) {
		// j: the Shop's answer: ok, message, count, line, cart_url, cart_label; plus results, one per line
		note.textContent = j.ok ? j.message : (j.message || 'Could not add it.');
	});
```

| Call | What it does |
|---|---|
| `add( lines, opts )` | Adds one line or several. `lines`: a variant id, `{ variant, qty, addons… }` (anything `POST cart/add` takes), or a list of them, sent one after another; it stops at the first that fails. On success it sets every cart count, sends a bubbling `fw-shop-cart-added` from `opts.from` (or the document; `detail`: `line`, `count`, `variant`, which is a list when several lines went in), flies to the cart and bumps it. Resolves (never rejects) to the last answer with `ok` true only when every line went in, and `results`, every answer in order, so a caller can tell which went in. A lost connection resolves to `{ ok: false, message }`. |
| `opts.fly`, `opts.flyOpts` | A picture to fly to the header's cart (the first cart count that can be seen). `flyOpts`: `max` (largest width in pixels, default 220), `part` (share of the picture's width, default 1), `x` (where across the picture it starts, 0-1, default 0.5), `turn` (degrees it turns on the way), `cut: true` for a see-through cut-out (no card shadow), `cls` (a class of your own on the flying picture). |
| `opts.icon` + `opts.from` | Instead of a picture, a small icon (an image address) rises from `opts.from` and rides up to the cart. |
| `opts.open` | Opens the header's cart afterwards, when it can be seen. |
| `post( path, body )` | Any Shop REST call with the key, for example `post('seats/add', {…})`. Resolves to the answer's JSON. |
| `count( n )` | Sets every cart count on the page and sends `fw-shop-cart-changed`. |
| `fly( img, flyOpts )`, `flyIcon( from, url )` | The flights on their own; both bump the cart when they land and resolve then. |
| `bump()`, `target()`, `open()` | Bump the cart (class `fw-shop-bump`), find the cart count that can be seen (`null` when none), open the header's cart. |

With less motion (`prefers-reduced-motion`) nothing flies; the cart just counts. The flying picture has the class
`fw-shop-fly` (`fw-shop-fly--icon`, `fw-shop-fly--cut`), fixed on top of the page; the bump is
`@keyframes fw-shop-bump`. `window.fwShopCart.version` is `1`.

## Add-ons

A product's add-on groups are in its meta, `FW_Shop_Products::get( $id )['addons']` (and `has_addons`):

```php
array(
    array( 'key' => 'buns', 'name' => 'Your buns', 'min' => 6, 'max' => 6, 'free' => 0, 'repeat' => 1,
        'choices' => array(
            array( 'key' => 'classic', 'label' => 'Classic', 'price' => 0.0, 'image_id' => 0, 'variant_id' => 27, 'off' => 0 ),
            array( 'key' => 'matcha',  'label' => 'Matcha',  'price' => 0.5, 'image_id' => 0, 'variant_id' => 29, 'off' => 0 ),
        ) ),
)
```

`max` 0 = no limit; `free` = picks included in the price (the dearest ones); `repeat` 1 = a choice may be picked
more than once; `variant_id` = the variant whose stock the choice draws on; `heap_id` (optional, 0 = none) = a see-through cut-out
of the choice for elements that draw picks onto the product (they fall back to `image_id`); `off` = "Not today". Write them
with `FW_Shop_Products::save( $id, array( 'addons' => $groups ) )`: `FW_Shop_Addons::clean()` keeps keys that
are already there and makes new ones (3-12 lower-case letters and digits).

**Picks** are `{ group key: { choice key: how many } }`. `FW_Shop_Addons::picks()` also takes
`{ group: [ choice, … ] }` and `[ "group:choice", … ]`.

```php
FW_Shop_Cart::add( $variant_id, 1, array( 'buns' => array( 'classic' => 2, 'matcha' => 4 ) ) );  // true | WP_Error
FW_Shop_Cart::quote( $variant_id, $picks, $qty );    // { price, total, addons: { text, picks } } | WP_Error
FW_Shop_Addons::price( $product, $picks, $qty );     // { picks, lines, extra, text } | WP_Error ("Cocoa is sold out.")
FW_Shop_Cart::set( '31~77006a884f', 2 );             // a line by its key: "variant~fingerprint"
```

A cart line's key is its variant id, or `variant~fingerprint` when it has picks, so the same picks add up on
one line. Each line in `FW_Shop_Cart::contents()` and each order item carries `addons`:
`{ text: "Your buns: 2 × Classic, 4 × Matcha", picks: [ { group, label, qty, price, variant_id } ] }`, a copy
like the item's name and price (`price` = what that pick added, after the included ones). `addons` is a column
of `{prefix}fw_shop_order_items` (database version 3). `FW_Shop_Addons::stock_needs( $items )` adds up what a
set of items takes from each variant, items and add-ons together; holds and stock use it.
`FW_Shop_Addons::html( $addons, $currency )` is the list shown under a line's name.

## Starter Sites

`FW_Shop_Starter_Site` (Shop 1.0.5) adds a `shop` part to the Template Library's `fw_starter_site_parts` filter. Its
export is the Shop JSON file (`FW_Shop_Import_Export::export()`, the same as Shop → Import / Export) with the three
email settings (`order_email`, `enquiry_email`, `low_stock_email`) removed, the Cart and Checkout page ids turned into
page keys, each product's `order` set to its place in the shop's own sort (menu order, then newest), plus `selling`,
the delivery zones, and `payments`: the Payments currency and, when it is on, the offline (bank transfer) method's
`label` and `instructions` (never a key). It is exported only when the site has products and the Starter Site includes pages.

On import it first renames any product whose handle is taken on the site (`classic-bun` → `classic-bun-2`, add-on
stock links follow), because `FW_Shop_Import_Export::import()` updates a product with the same handle and a Starter
Site only adds; it drops the settings when the site already has products. Then it runs the import with the page keys
mapped to the new page ids, saves the delivery zones when the site has none, on a site with no products sets the
Payments currency and turns the offline method on with its words when no method is on, starts selling when the
template was, and returns the new product and category ids and
the options it changed (`fw_ext_shop`, `fw_ext_shop_shipping`, `fw_ext_payments`) so Undo can put them back. The Products element's
`categories` attribute travels as `{{upk:term:fw_product_cat.<slug>}}` tokens.

Since Shop 1.0.12 the part also maps the elements that pick by id, so their picks survive the move: the `products`
attribute of `shop_product_form`, `product_wall`, `product_arc` and `weigh_scale` (product ids), and the `categories`
attribute of `shop_products`, `product_wall`, `product_arc`, `weigh_scale` and `menu_book` (category ids). Some of these
are Shortcodes Library downloads; a site without one simply has nothing to map. An element that picks by SKU needs no
mapping.

## Product addresses

Products live at `/<product base>/<handle>/`, the shop page at `/<shop base>/` and categories at
`/<category base>/<slug>/`. The defaults are `product`, `shop` and `product-category`, or `catalog-item`, `catalog` and
`catalog-category` when WooCommerce is active (so the two never fight over an address); the bases are set in Shop →
Settings. WordPress serves these addresses only after it rebuilds its rewrite rules, and since Shop 1.0.12 the shop does
that itself, once, whenever its version or any of the three bases changes (a new install, an update, WooCommerce turned
on or off) as well as after its settings are saved. It keeps the last state in the `fw_ext_shop_rewrite_sig` option, so
there is no need to re-save Settings → Permalinks after an update.

## Packing slips and invoices

Since Shop 1.0.13, `FW_Shop_Documents` prints packing slips and connects an order to its invoice. Invoices themselves
belong to Payments (`FW_Payments_Invoices`); the Shop never numbers a document.

```php
// The page with the packing slips of orders 12 and 13 (signed: only for people who can run the shop).
$url = FW_Shop_Documents::slip_url( array( 12, 13 ) );

// What a slip lists for an order: the physical items, less what was refunded.
$lines = FW_Shop_Documents::slip_lines( FW_Shop_Orders::get( 12 ) );
// [ { name, variant, sku, qty, refunded, addons: [ "Extras: Gift wrap" ] } ]

// The whole slips page as HTML (one .sheet per order, page breaks when printed).
$html = FW_Shop_Documents::slips_html( array( FW_Shop_Orders::get( 12 ) ) );

// The order's invoice and credit notes, oldest first: { type: invoice|credit, number, amount, currency, issued_at, url }.
$docs = FW_Shop_Documents::invoices( $order );

// An order paid before invoices were switched on: make its invoice now (WP_Error when it cannot have one).
if ( FW_Shop_Documents::can_make_invoice( $order ) ) {
    $doc = FW_Shop_Documents::make_invoice( $order );
}
```

The slips page is `admin-post.php?action=fw_shop_slips&orders=12,13` (or `orders[]=12&orders[]=13`) with a
`fw_shop_slips` nonce, up to 100 orders at a time. The two settings it reads are `slip_address` and `slip_note` in
`fw_ext_shop` (both travel in a Shop file export). Two filters change it:

```php
// Leave a free gift off the slip.
add_filter( 'unysonplus_shop_packing_slip_items', function ( $lines, $order ) {
    return array_values( array_filter( $lines, function ( $l ) {
        return 'GIFT-1' !== $l['sku'];
    } ) );
}, 10, 2 );

// Add your own CSS to the page.
add_filter( 'unysonplus_shop_packing_slip_html', function ( $html, $orders ) {
    return str_replace( '</style>', '.sheet h1 { font-size: 22px; }</style>', $html );
}, 10, 2 );
```

## The shop's own words

Two settings in `fw_ext_shop` (both travel in a Shop file export), since Shop 1.0.15:

- `shop_title`: the shop page's heading. The shop applies it through `get_the_archive_title` and WordPress's
  `post_type_archive_title` filter, so the browser title and the SEO extension's `%%post_type_plural%%` /
  `%%archive_title%%` tags on the archive follow it. On a category page `get_the_archive_title` returns the
  category's plain name.
- `add_label`: the product page's Add to cart button (`FW_Shop_Pages::add_to_cart()`), its text and `data-label`.
  The Products element's `add_label` attribute and the header cart's labels are separate.

```php
FW_Shop_Settings::save( array( 'shop_title' => 'All the books', 'add_label' => 'Add to my pile' ) );
```

## Hooks

| Action | When |
| --- | --- |
| `unysonplus_shop_product_saved ( $id )` | A product was saved through the shop |
| `unysonplus_shop_stock_changed ( $variant, $after, $delta, $reason, $ref )` | A stock number changed |
| `unysonplus_shop_low_stock ( $variant, $level )` | Once, when a variant falls to its low level |
| `unysonplus_shop_enquiry ( $enquiry, $product )` | A visitor asked about a product |
| `unysonplus_shop_downloaded ( $grant, $file )` | A customer downloaded a file |
| `unysonplus_shop_imported ( $report )` | An import finished |
| `unysonplus_shop_before_single`, `unysonplus_shop_after_single ( $product )` | Around the product page |
| `unysonplus_shop_order_{status} ( $order )` | An order reached a status: `_paid`, `_shipped`, `_cancelled`… |
| `unysonplus_shop_order_status ( $order, $old )` | After any status change |
| `unysonplus_shop_order_refund ( $order, $amount )` | Money was returned on an order (`FW_Shop_Refunds::$current` has the items and reason when made from the order) |

| Filter | Use |
| --- | --- |
| `unysonplus_shop_product` | Change a product as it is read |
| `unysonplus_shop_products_query` | Change the `WP_Query` arguments of a product list |
| `unysonplus_shop_price_html` | Change how a price is written |
| `unysonplus_shop_shows_price` | Decide who sees a price (a trade-customer role, for example) |
| `unysonplus_shop_catalog_button` | Change the product button |
| `unysonplus_shop_product_action` | Replace the product button altogether |
| `unysonplus_shop_card`, `unysonplus_shop_single` | Change a card's or the product page's HTML |
| `unysonplus_shop_specs` | Add, change or hide specification rows |
| `unysonplus_shop_enquiry_mail`, `unysonplus_shop_low_stock_mail` | Change an email, or return `false` to send none |
| `unysonplus_shop_enquiry_to_crm` | Whether enquiries go to the CRM |
| `unysonplus_shop_setting` | Change a setting as it is read |
| `unysonplus_shop_capability` | Who may run the shop (default `manage_options`) |
| `unysonplus_shop_selling` | Whether the shop sells |
| `unysonplus_shop_cart` | Change the cart's contents as they are read |
| `unysonplus_shop_shipping_methods ( $methods, $address, $contents )` | Add or change delivery choices (a carrier's live rates) |
| `unysonplus_shop_countries` | Rename or add countries |
| `unysonplus_shop_email ( $mail, $type, $order )` | Change an order email, or return `false` to send none |
| `unysonplus_shop_customer_role` | The role of an account made at checkout |
| `unysonplus_shop_packing_slip_items ( $lines, $order )` | Change what a packing slip lists |
| `unysonplus_shop_packing_slip_html ( $html, $orders )` | Change the whole packing slips page |

Example: show prices only to a "trade" role.

```php
add_filter( 'unysonplus_shop_shows_price', function ( $yes, $product ) {
    return current_user_can( 'trade_customer' );
}, 10, 2 );
```

## Tables

`{prefix}fw_shop_variants`, `fw_shop_stock_log`, `fw_shop_holds`, `fw_shop_enquiries`, `fw_shop_downloads`,
`fw_shop_carts`, `fw_shop_orders`, `fw_shop_order_items`, `fw_shop_order_events`.
They are kept when the extension is switched off.
