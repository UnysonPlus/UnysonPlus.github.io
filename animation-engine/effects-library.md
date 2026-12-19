---
sidebar_position: 2.5
title: Effects library
description: A short, curated list of ready-made WordPress animation effects in the Unyson+ page builder - each with a moving preview, a live demo and one-click Add to page, and each checked to work on a phone, respect reduced motion and stay within the performance budget.
keywords: [effects library, product orbit 3d model, image ripple, painted highlight, wordpress animation effects, ready-made effects, page builder, particle effects, shader background, flip card, image trail, exploded view, reduced motion, performance budget]
---

# Effects library

The Effects library is a short list of ready-made effects you can drop onto a page in one click. They are in
[the Library](/page-builder/library) of the page builder, listed under the element that makes them: watch an effect move in its preview, look at it live on its demo page, then press **Add to page**.

It is deliberately short. An effect joins the library only if it passes three checks, and the Library tells you how it
passes them:

- **It works on a phone.** The **Phone** line says what changes on a small screen (fewer particles, a tap instead of a hover,
  a picture beside its name instead of one that follows the pointer).
- **It has a reduced-motion version.** When a visitor's device asks for less motion, the effect shows a still or
  calmer version, and the **Less motion** line says which.
- **It stays within the [performance budget](/animation-engine/performance#guardrails).** The **Weight** line says
  which it is: **Light** (a canvas or CSS effect, cheap on any device) or **Medium** (a live WebGL shader, with a lower
  resolution on phones and paused off screen). Nothing **Heavy** is in the list today.

<img src="/img/animation-engine/effects-library/effects-library-modal.webp" alt="The Library window on its Shortcodes tab with WebGL Object chosen: the panel on the right shows a moving preview, then its ready-made versions, with the phone, less-motion and weight checks of the open one and its Add to page button" width="825" />

## How to use it

1. Edit a page with the page builder. The Animation Engine extension must be active.
2. In the builder's toolbar, click **Library**, then the **Shortcodes** tab.
3. Search for an effect by name, such as "black hole", or click the element that makes it. The table below names the
   element of each effect.
4. In the panel on the right, click an effect under **Ready-made versions** to open it and play its preview.
5. Press **Demo** to see it live on its demo page, or **Docs** for its full options.
6. Press **Add to page**. The effect is added as a new section at the end of the page, with its colours and settings
   as in the demo. A short note confirms it. You can add several before closing.
7. Close the library (the × button, Esc, or a click outside it), move the new section where you want it, and change
   its text and options like any other element.

Effects marked **Add your pictures** (Image Trail, Hover Image List, Image Ripple, Liquid Image, Gallery
Handoff) are added without pictures: open the element and choose your own. **Product Orbit 3D** is marked **Add your
3D model**: open the WebGL Object and pick your `.glb` file in **3D model**. The library never copies the demo
site's photos or models into your page.

If an effect needs an element you have not downloaded yet, such as Shade Picker, the panel says so. Click **Download**
first, then add the effect.

## What is in it

| Effect | Element | Kind | What it adds | Phone | Less motion | Weight |
|---|---|---|---|---|---|---|
| [Light Path](/animation-engine/particle-effects#light-path-a-stream-of-light-down-the-page) | Particle Effects | Scroll | A Section with three steps and a stream of light that follows the scroll through them | Fewer particles, same path | The whole path shown lit | Light |
| [Particle Vortex](/animation-engine/particle-effects) | Particle Effects | Particles | A spiral galaxy that turns faster as the page scrolls | Fewer particles | A still frame | Light |
| [Light Filaments](/animation-engine/particle-effects) | Particle Effects | Particles | Glowing strands that bend away from the pointer | Fewer strands; follows a finger | A still frame | Light |
| [Particle Words](/animation-engine/particle-effects) | Particle Effects | Text | Your words in particles that scatter on scroll | The words resize to fit | The words shown whole | Light |
| [Black Hole](/animation-engine/webgl-object) | WebGL Object | Backgrounds | A Section with a black-hole shader behind a heading | Lower resolution, paused off screen | One still frame | Medium |
| [Drifting Clouds](/animation-engine/webgl-object) | WebGL Object | Backgrounds | A band of slowly rolling clouds | Lower resolution, paused off screen | One still frame | Medium |
| [Exploded View](/animation-engine/interactive-reveal) | Interactive Reveal | Interactive | A product that comes apart into labelled layers on hover (uses the bundled demo gadget) | Opens with a tap | Shown already apart | Light |
| [3D Flip Cards](/animation-engine/flip-card) | Image Box | Interactive | Three cards that turn over on hover | Turns over with a tap | A quick fade | Light |
| [Painted Highlight](/animation-engine/painted) | Special Heading | Text | A heading whose key words get a real marker stroke painted behind them as they come into view | The same stroke, sized to the words | The stroke shown already painted | Light |
| [Watercolour Wash](/animation-engine/painted) | Special Heading | Text | A soft watercolour wash that spreads behind a whole block of text | The wash fits the smaller block | The wash shown already painted | Light |
| [Letter Push](/animation-engine/physics) | Special Heading | Interactive | A heading whose letters lean and slide away from the pointer, then spring back | Follows a finger | The letters stay still | Light |
| [Image Ripple](/animation-engine/webgl-object) | WebGL Object | Pictures | A photo that ripples like water under the pointer | Ripples follow a finger; lower resolution | The photo, still | Medium |
| [Liquid Image](/animation-engine/webgl-object) | WebGL Object | Pictures | A photo that smears like liquid paint behind the pointer and settles back | Follows a finger; lower resolution | The photo, still | Medium |
| [Gallery Handoff](/animation-engine/motion-gallery) | Motion Gallery | Pictures | One set of photos that flies from a 3D ring into a wave grid, then a fan, as the page scrolls | Each design fits the screen | Each design shown at rest, no flights | Light |
| [Product Orbit 3D](/animation-engine/webgl-object#product-orbit-with-a-3d-model) | WebGL Object | 3D | Your 3D model in studio light, with the camera circling it as the page scrolls | Lower resolution, paused off screen | One still view of the model | Medium |
| [Image Trail](/animation-engine/image-trail) | Image Trail | Pictures | A pointer trail of your photos | Follows a finger, or plays by itself | A few still pictures | Light |
| [Hover Image List](/animation-engine/hover-image-list) | Hover Image List | Pictures | A list of names whose pictures slide in on hover | Each picture beside its name | Pictures appear without sliding | Light |
| [Shade Picker](/animation-engine/shade-picker) | Shade Picker (a download) | Interactive | One product photo in every colour it comes in; the chosen shade spreads across the picture | Photo on top, words and colours under it | Colours change at once, without spreading | Medium |

Each effect has its own demo page on [demos.unysonplus.com](https://demos.unysonplus.com/animation-engine/), linked
from its entry in the panel.

## On a phone

The Library works on a small screen too: it fills the screen, and the panel sits above the cards. Tap an element to go
up to it.

<img src="/img/animation-engine/effects-library/effects-library-phone.webp" alt="The Shortcodes tab on a phone-sized screen, with an element and its ready-made versions open" width="390" />

## For developers: add or remove effects

The list is built in `animation-engine/includes/effects-library.php` and passes through the `upw_effects_library`
filter, so a theme or extension can add its own effects or remove some. Each entry is an array:

| Key | What it is |
|---|---|
| `id` | A unique slug. The preview is looked up as `static/img/effects-library/<id>.webm` and `<id>.jpg` in the Animation Engine, unless you give `preview` / `poster` URLs yourself. |
| `title`, `desc` | The effect's name and one-line description. |
| `cat` | Its kind: one of `scroll`, `particles`, `text`, `backgrounds`, `interactive`, `pictures`, `3d`. |
| `demo`, `docs` | Links for the Demo and Docs buttons. |
| `phone`, `reduced` | What the effect does on a phone and for visitors who ask for less motion. Fill both: that is the rule for joining the list. |
| `weight` | `light`, `medium` or `heavy`. |
| `needs` | Optional. `images` shows the **Add your pictures** note, `model` the **Add your 3D model** note. |
| `items` | The builder section to add: `{ type: 'section', _items: [ { type: 'column', width: '1_1', _items: [ { type: 'simple', shortcode, atts } ] } ] }`. Every element and layout item gets a fresh `unique_id` when added. The effect is listed under the first element in it that is not a Special Heading or Text Block. |

```php
add_filter( 'upw_effects_library', function ( $list ) {
	$list[] = array(
		'id'      => 'my-glow',
		'title'   => 'Soft Glow',
		'desc'    => 'A slow glow behind a heading.',
		'cat'     => 'backgrounds',
		'demo'    => 'https://example.com/glow-demo/',
		'docs'    => 'https://example.com/docs/glow/',
		'phone'   => 'Same glow, smaller',
		'reduced' => 'A still glow',
		'weight'  => 'light',
		'preview' => get_stylesheet_directory_uri() . '/fx/my-glow.webm',
		'items'   => array( 'type' => 'section', 'atts' => (object) array(), '_items' => array(
			array( 'type' => 'column', 'width' => '1_1', 'atts' => (object) array(), '_items' => array(
				array( 'type' => 'simple', 'shortcode' => 'special_heading', 'atts' => array( 'title' => 'Hello' ) ),
			) ),
		) ),
	);
	return $list;
} );
```

## Limits

- Effects are added at the end of the page; move the section afterwards.
- Previews are short recordings of the demo pages (about 4 seconds each, a few dozen KB). One loads when
  you open its element, and it does not play for anyone whose device asks for less motion.
- The list grows as new effects pass the three checks; see the [roadmap](/animation-engine/roadmap) (step 12j).
