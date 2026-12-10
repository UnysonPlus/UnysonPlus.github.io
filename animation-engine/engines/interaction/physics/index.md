---
sidebar_position: 3
title: Physics Effects
slug: /physics
---

# Physics Effects

:::tip[Try it live]
Grab, fling and poke all 27 effects in the **[Physics playground](./playground.mdx)** — drag &
throw, cursor spring/attract/repel, float/pendulum/orbit, gravity drop, jelly/recoil/spin — and
copy the generated sample.
:::

Physics-driven motion you can attach to **any element** — grab-and-throw, buoyant floating, gravity drops, jelly wobbles and more. It runs on a tiny built-in spring/verlet integrator, **no library**.

## Live demo

**→ [See it in the Animation Engine demos](https://demos.unysonplus.com/animation-engine/physics/)** — an interactive showcase you can explore.

## Where to find it

Open any element → **Animations** tab → **Add Animation → Interaction → Physics**. The picker is a **popover of animated tiles** (each previews its motion, with the effect name on it). Remove the card (×) for no physics.

## The effects

**29 effects**, in six groups (the picker's tabs):

| Group | Effects |
| --- | --- |
| **Drag** | Draggable (grab & throw — spring back or glide to a stop) · Slingshot |
| **Pointer** *(skipped on touch)* | Spring Follow · Attract · Repel · Orbit Cursor · Rubber Band · Inertia Tilt |
| **Ambient** *(continuous)* | Float · Levitate · Wind Sway · Pendulum · Wobble · Breathing · Drift · Orbit Point |
| **Entrance** *(on scroll-in)* | Gravity Drop · Gravity Rise · Weight Sag · Ragdoll · Pop In |
| **Groups** *(many items inside one element)* | [Gravity Pile](#gravity-pile) · [Repel Field](#repel-field) |
| **Reaction** | Bounce Box (bounces around inside its parent) · Jelly · Squash & Stretch · Recoil · Shake · Momentum Spin *(the last five fire on hover / click)* |

Each effect reveals its own options (stiffness, damping, strength, distance, trigger, axis lock, and so on) once you pick it — with sensible defaults, so most effects work the moment you select them.

## Set it up

1. Open any element → **Animations** tab → **Add Animation → Interaction → Physics**.
2. Pick an effect from the popover — e.g. **Draggable**, **Float**, **Pop In** or **Jelly**.
3. Tune its options if you like, then **Save**.
4. View the page — drag effects are grab-and-throw, ambient effects loop, entrance effects play as they scroll in, reaction effects fire on hover/click.

## Group effects {#group-effects}

Most physics effects move one element. The two **Groups** effects move **many items inside one element**, so add them to
the section, column or flexbox that *holds* the items.

**What moves** decides what counts as an item:

| What moves | Use it for |
| --- | --- |
| **Each item inside (automatic)** | The columns of a section, the elements in a column, the tags in a row |
| **Images and icons** | Only the pictures, for example a logo wall |
| **Buttons and links** | Only the buttons |
| **Each word / Each letter** | A headline that falls apart or runs from the cursor |
| **A CSS selector** | Anything else: type the selector, such as `.my-tag` |

### Gravity Pile {#gravity-pile}

The items become solid objects. They fall in when the visitor scrolls to them, bump into each other and pile up, and can
be **dragged and thrown**. Pills and circles roll; square corners land flat.

1. Put your tags, buttons or logos in a column of their own (a heading in the same column would fall too).
2. Open that column → **Animations → Add Animation → Physics → Groups → Gravity Pile**.
3. Set **Minimum height** to 400-600 px so there is room to fall, then **Save**.

| Option | What it does |
| --- | --- |
| **Motion** | **Fall and pile up**, **Float and bounce** (no gravity; they drift and bounce off the edges) or **Gather in the middle** |
| **Cursor** | **Drag and throw**, **Push away** or **Nothing** |
| **Click to throw up** | A click on the empty space throws the items near it |
| **Gravity** | 1 is normal; lower falls slowly |
| **Bounciness** | How much they bounce |
| **Minimum height** | Room for the pile. On a narrow phone the pile is taller, so leave space |

Links still work: a drag never counts as a click. Up to 60 items.

### Repel Field {#repel-field}

Every item near the cursor moves away from it and springs back when the cursor leaves. On a phone the items move away
from the finger.

| Option | What it does |
| --- | --- |
| **Direction** | **Away from the cursor** or **Toward the cursor** |
| **Radius** | How near the cursor has to be |
| **Distance** | How far an item can move. Use 20-40 for letters, 40-80 for cards |
| **Springiness** | How quickly it moves and returns |
| **Turn** | How much an item tilts as it moves |

Up to 200 items. *Repel* (in the Pointer group) is the single-element version.

## Performance & accessibility

- **One shared loop.** A single render loop drives every physics element on the page.
- **Loads only when used** — the runtime is enqueued only on pages with a physics effect.
- **Reduced motion** skips **all** physics (every one is motion).
- **Group effects** stop running once everything is at rest, keep the original text for screen readers, and work on touch.
- **Touch:** pointer-following effects (Spring Follow, Repel, Orbit Cursor…) are skipped on touch screens, and every effect honours the engine-wide **Disable heavy effects on mobile** setting on phones.
- **Keyboard:** **Draggable** and **Slingshot** can be moved with the **arrow keys** once focused (with the same spring-back or glide), and **Esc** or **Home** snaps them back to where they started.
- **Off-screen pause:** continuous effects pause when scrolled out of view or the tab is hidden.

:::note[One effect per element]
Group effects move the items without touching their transform, so cards keep their own hover effects. Every other physics effect overwrites the element's transform each frame, so a physics effect and an entrance transform on the **same** element don't combine — physics wins. Put them on different elements if you need both.
:::
