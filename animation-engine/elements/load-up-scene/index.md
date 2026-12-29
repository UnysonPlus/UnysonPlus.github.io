---
sidebar_position: 12.95
title: Load-up Scene
slug: /load-up-scene
description: A 3D driveway behind the page. Visitors throw things into a trailer and watch the price add up; scrolling loads the rest and drives past the towns you serve.
---

# Load-up Scene

A 3D driveway fills the background of the page. Visitors click a thing, or pick it up and throw it, and it lands in the
trailer while the price adds up. As they scroll, the rest loads itself, the truck drives down a street past the towns you
serve, and the page ends on an empty driveway with your phone number painted on it.

<img src="/img/animation-engine/load-up-scene/driveway.webp" alt="A driveway with a sofa, boxes, a fridge and tires in front of a green house, an empty orange trailer beside them and a price of 0 dollars" width="1280" />

It suits a business that takes things away or moves them: junk removal, moving, storage, equipment hire.

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/load-up-scene/)**.

## Get it

It is a download of about 5 MB, because the 3D models come with it. Open **Library** above your page, then **Shortcodes**,
find **Load-up Scene** in the **Animation Engine** group and click **Download**. It needs Animation Engine 1.6.24 or later.
See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).

## Set it up

The scene stands still behind the page. Your own sections lie over it, and each part of the story belongs to one of them.

1. Add the sections, in this order, with **no background of their own**, and give each a **CSS ID** (Advanced tab). Put
   each one's content in one Flexbox.
   - The opening, one screen high, at the top of the page.
   - The price, right after it.
   - The drive, right after that.
   - Any ordinary sections, with a background.
   - The last section.
2. Add **Load-up Scene** anywhere on the page. It takes up no room.
3. In its **Sections** tab, type the CSS IDs. A part you leave empty is left out.
4. In **Things**, set the names and prices. In **Look**, type your towns and the words for the last driveway.

You don't set the height of the sections: **Its length (screens)** does it. More screens make that part slower.

## The four parts

| Part | What happens |
| --- | --- |
| **The driveway** | The garage door rolls up, everything tumbles out and the trailer backs in. Then visitors click things or throw them. |
| **The price climbs** | Scrolling loads everything that is left, one by one. What a visitor already picked is in the trailer first. |
| **The drive** | The truck drives past your towns. The street grows with the list. |
| **The empty driveway** | The camera rises over the empty driveway, with your words painted on the ground. |

While the scene follows a part, its content stays on screen and the part scrolls under it. Its section's own top and
bottom padding moves onto that content, so the words keep the same room from the top of the screen (and from the site
header) as on the page without 3D. Set the room with the section's padding as usual. If the Flexbox inside has its own
padding, that is used instead. (Load-up Scene 1.0.6)

<img src="/img/animation-engine/load-up-scene/loaded.webp" alt="The trailer loaded to the top with a sofa, boxes, a fridge and tires, beside the words: You pay for the space it takes up, 595 dollars" width="1280" />

<img src="/img/animation-engine/load-up-scene/towns.webp" alt="The truck and its loaded trailer driving down a street of wooden houses, past large solid letters with the names of towns" width="1280" />

## Things

Between 5 and 15 works best. Their order is the order in which the trailer fills.

| Option | What it does |
| --- | --- |
| **Name**, **Price** | The price is a number without the currency. |
| **Model** | One of 13 supplied ones (sofa, armchair, plastic chair, mattress, cabinet, bookshelf, fridge, stove, washing machine, TV, boxes, trash bags, tires), or your own. |
| **My own model** | A `.glb` file, best under 500 KB, with its height in metres. |
| **Place on the driveway**, **Place on phones** | Three numbers: metres to the right, metres forward, and the turn in degrees. Empty = placed for you. |
| **Starting price** | Added once, as soon as one thing is picked. |
| **Currency sign**, **The sign goes** | `$60` or `60 €`. |

## Words that follow the visitor

Type these anywhere on the page, in a heading or a text, and they change as things are loaded:

| Type this | Visitors see |
| --- | --- |
| `{total}` | The price so far |
| `{things}` | What was picked, as a list |
| `{last thing}` | The last thing loaded, with its price |
| `{load}` | How full the trailer is, in words |

The wording for an empty trailer, a few things or a full load is in the **Words** tab.

To write one of these words as it is (to explain it on the page, say), put a backslash before it, `\{total}`, or put
it in inline code. Text inside the CSS class `no-loadup` is left alone too. (Load-up Scene 1.0.2)

- A link or button to `#load-all` takes everything, and one to `#load-none` puts it all back.
- The CSS class `upw-when-picked` shows an element only once something is picked; `upw-when-empty` only before that.
- In the page builder and the Live Editor these words show as a visitor first reads them. Open the text to see and
  change its braces. In the Live Editor, what needs a pick first is faint until you point at it. (Load-up Scene 1.0.1)

## Look

<img src="/img/animation-engine/load-up-scene/painted.webp" alt="The empty driveway seen from above, with a phone number painted on the concrete in large white digits" width="1280" />

| Option | What it does |
| --- | --- |
| **Towns on the way** | One per line. Each becomes large solid letters in the font of your headings. Search engines read them too. |
| **Words painted on the last driveway** | One or two lines. |
| **Name on the truck's door**, **Or a logo on the door** | The door is white. |
| **House wall**, **Garage door**, **Trailer**, **Stripe on the truck**, **Sky** | Colours. The wall is also behind the page while the scene loads, so keep your words readable on it. |
| **The 3D starts** | *Right away*, or *When the visitor first moves, taps or scrolls*. See [A faster page](#a-faster-page). |
| **Opening** | Off = everything is already on the driveway when the page opens. |
| **Still picture**, **Still picture for phones** | Shown where 3D can't run, and before the scene when it waits for the visitor. Best 1920 × 2133 and 900 × 2250. Empty = a supplied one. |

## A faster page

Starting the 3D keeps a phone busy for a moment, and speed tests such as PageSpeed count that. In the **Look** tab, set
**The 3D starts** to **When the visitor first moves, taps or scrolls**:

- Visitors first see a still picture of the driveway. The 3D takes its place, in the same spot, after their first move.
- A thing they click before that is remembered, and flies into the trailer once the scene is there.
- Nothing 3D is downloaded for someone who doesn't move, tap or scroll. On our test page this took the blocking time on a phone from
  1.8 seconds to zero, and the download from 5.8 MB to 0.9 MB.
- The **opening is not played**, because everything already stands on the driveway.

The supplied still pictures show the supplied things and colours. If you changed either, add pictures of your own driveway,
or visitors see the change.

## Good to know

- **The price is a guide.** Nothing is sent or booked. Say in your text when the final price is agreed.
- **One per page.** It is the background of the whole page.
- **Loading.** Your text shows at once. The 3D loads after it, behind the words. What makes throwing work
  (about 3 MB) is only fetched when someone moves the mouse over the driveway or touches a thing.
- **Phones** get their own camera and their own places. Scrolling works as usual; a tap loads a thing.
- **With reduced motion** there is no opening and nothing flies: things are simply in the trailer.
- **Where 3D can't run**, the still picture is shown with the things as buttons under it, and the price still adds up. The
  editors show the still picture too.
- **Screen readers** get the things as a list of buttons with their prices.
