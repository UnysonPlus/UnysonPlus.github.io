---
sidebar_position: 8.6
title: Scroll Color Shift
slug: /scroll-color-shift
---

# Scroll Color Shift

:::tip[Try it live]
Scroll through the palette in the **[Scroll Color Shift playground](./playground.mdx)** — drag the
vertical scroll and watch the background morph section-to-section; recolour any section and tweak the
transition. It runs the real "which section crosses the middle" pick + CSS transition.
:::

Give each **Section** a target colour, and the **page background smoothly morphs** from one section's colour to the next as the visitor scrolls — the agency-site "scroll colour shift". One passive scroll check picks whichever section is crossing the middle of the screen and transitions the colours. No library.

It has two styles:

- **Color Shift**: one colour (plus optional text and accent colours) per Section.
- **Chapters**: one Section holds a list of colour sets, and the colour follows the **active chapter** inside it: the slide a Carousel is showing, the tab that is open, the Scrollytelling step or scene, the Horizontal Scroll panel in the middle, or simply how far you have scrolled through the Section. This is the "scroll-driven theme": a product page that turns dark for one feature and light for the next, or a slider whose whole band takes the colour of each slide.

## Live demo

**→ [See it in the Animation Engine demos](https://demos.unysonplus.com/animation-engine/scroll-color-shift/)** — an interactive showcase you can explore.

## Where to find it

It's a control of the **Section** and the **Flexbox** (from Animation Engine 1.5.99; everywhere below, "Section" means either): open one → **Animations** tab → **Add Animation** → **Scroll** → **Scroll Color Shift**, and pick the **Color Shift** or **Chapters** tile.

- **Color Shift**: set the section's page colour. Do the same on several sections down the page and the background glides between them as you scroll.
- **Chapters**: add a colour set for each chapter (two are there to start with). Put a Carousel, Tabs, a Scrollytelling story or a Horizontal Scroll in the same Section, or just make the Section tall, and choose whether the colours go on the whole page or only on this Section.

## Options

### Color Shift

| Option | Notes |
| --- | --- |
| **Page colour** | The background the page morphs to while this section is in view (preset or custom). |
| **Text colour** *(optional)* | Also change the text colour (headings, paragraphs, list items) so it stays readable on the new background. |
| **Accent colour** *(optional)* | Also change the site's primary colour, so links, highlights and buttons that use it re-tint to match. |
| **Transition (s)** | How long the colour glide takes: 0.2–2 s, default 0.6. |

### Chapters

| Option | Notes |
| --- | --- |
| **Recolour** | **The page** (the whole page takes the chapter's colours while this Section is the one in the middle of the screen) or **This section only** (only the Section changes; the rest of the page is untouched). |
| **Chapter colours** | One set per chapter, in order: **Background**, **Text colour**, **Accent colour**, plus a **Name** that is only there to tell the sets apart in the editor. With fewer sets than chapters, the sets repeat (two sets alternate). |
| **Transition (s)** | How long each colour change takes: 0.2–2 s, default 0.6. |

**What counts as a chapter.** The first of these that the Section holds decides:

1. a **Scrollytelling** story: each step (Media Panel + Steps) or scene (Full-screen Stage);
2. a **Carousel**: each slide, including while it autoplays or is dragged;
3. **Tabs**: each tab;
4. a **Horizontal Scroll**: the panel nearest the middle of the screen;
5. none of these: the Section is split evenly by how far you have scrolled through it, one part per colour set. A Section three screens tall with three sets changes colour about once per screen.

<img src="/img/animation-engine/scroll-color-shift/chapters.webp" alt="Three moments of one tall section: a dark Night chapter with white text and a green link, a light Mint chapter with dark text, and a deep blue Ocean chapter with a yellow link" width="800" />

<img src="/img/animation-engine/scroll-color-shift/chapters-carousel.webp" alt="A section with a carousel, recoloured to the light Mint set while the carousel shows its second slide" width="600" />

*Above: one Section, scrolled through, takes its three sets in turn. Below: with **This section only**, a Carousel's Section takes the colours of the slide it is showing.*

:::info[Where the colour goes]
The effect colours the **page** behind your content. It also paints the colour on any page wrapper the theme draws its background on (and switches off a background image there while a colour is on), and on the marked Section itself when that Section has a plain colour of its own. Other Sections with their own background keep it, and a marked Section with a **photo** background keeps the photo.

Text inside a box that has its own background (a tab panel, card, accordion, icon box, pricing table) keeps the theme's colours, since they were chosen for that box.
:::

:::tip[Bring the page back]
After the last marked Section the page **keeps** its colour, so the journey does not snap back halfway down the page. To return to your normal colours, give the next Section a **Color Shift** in those colours (for example white with dark text).
:::

## Performance & accessibility

- **One CSS transition**, driven by the engine's shared frame loop. It only works out the colour again when the page scrolled, the window was resized, or a slide, tab or step changed inside a Chapters section; when nothing moves it costs nothing.
- **Loads only on pages that use it.**
- **Reduce motion**: when the visitor asks for less motion (and the Animation Engine's "respect reduced motion" setting is on), the page keeps its own colours and nothing changes as you scroll.

:::tip[Palette journey]
Give your hero a deep colour, the next section a light cream, the next a brand tint — scrolling becomes a guided palette journey. Set a matching **Text colour** on the dark sections so copy stays legible.
:::
