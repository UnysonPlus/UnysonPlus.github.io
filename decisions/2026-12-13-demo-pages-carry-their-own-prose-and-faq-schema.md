---
slug: demo-pages-carry-their-own-prose-and-faq-schema
title: "Should a live demo page describe its feature in prose, or leave that to the docs?"
authors: [jon]
tags: [agentic-browsing, seo, motion-gallery]
date: 2026-12-13
description: "A demo page that only shows the effect running is invisible to search engines and AI assistants, which read text. Each demo now opens with a short crawlable explainer and closes with an FAQ that emits FAQPage schema. The manual stays the single canonical option reference."
---

**The question:** "Does it help with SEO if we put more description on each demo — how it animates, how it works — for when someone asks an AI assistant like ChatGPT? Or does docs.unysonplus.com already cover it?"

<!-- truncate -->

## Context

The Motion Gallery demo pages (`/motion-gallery/<design>/`, one per design) were almost pure motion: a hero, a stack of live galleries, a short setup section, a call to action. A person watching the Carousel Ring spin understands it instantly. A search engine or an AI assistant does not — both read text, and there was barely any on the page about what the design is, how it moves, or where it fits. The only real prose lived in the manual on docs.unysonplus.com.

That raised a real worry about duplicate content: if every demo repeats the manual's option reference, Google sees two thin copies of the same thing and ranks neither, and the demo competes with its own docs.

## Options considered

- **Leave the demos as-is, let the docs carry all the text.** Simplest. But the demo page is the one that ranks for "carousel ring 3D gallery" and the one an AI assistant lands on when someone asks "how do I make photos spin in a ring on WordPress" — and it had nothing quotable. The running effect is worth nothing to a crawler.
- **Copy the manual's option reference onto each demo.** Fills the page with text, but it is the *same* text as the docs: duplicate content that helps neither page, and a maintenance burden (two copies of every option to keep in step).
- **Give each demo its own short, page-specific prose plus a structured FAQ, and keep the manual as the canonical reference.** The demo answers "what is this, how does it move, where would I use it, how do I add it" in a few sentences written for *that* design; the manual stays the one place that documents every option in full. No overlap, two different jobs.

## Decision

Each Motion Gallery demo page now opens, right under the hero, with a three-paragraph **"What it is"** explainer and closes, just before the call to action, with a five-question **FAQ** that emits `FAQPage` JSON-LD (the accordion's `faq_schema` option). The prose is generated per design from the design's own one-line blurb and its family, with one branch that tells the truth about the engine: the CSS-3D designs say "built from CSS 3D transforms… no WebGL… lightweight", the real-3D designs say "a real-time WebGL 3D scene rendered on the GPU". The manual on docs.unysonplus.com stays the single canonical option reference — the demo links to it rather than repeating it.

The generator lives in the demo builder (`11-3d-gallery-demos.php`), so a forced rebuild reproduces exactly what is live, and the per-design copy is derived, never hand-maintained per page.

## Why

A demo that only runs is invisible to the two audiences that arrive through text — search engines and AI assistants — which is most of the discovery that is not word-of-mouth. The page-specific explainer gives them something real to quote about *this* design without competing with the manual, and the `FAQPage` schema makes each answer eligible for an expandable rich result and easy for an assistant to lift verbatim. Splitting the jobs — demo prose answers "what and where", the manual answers "every option" — avoids the duplicate-content trap that copying the reference would have created, and keeps one source of truth for the options so they never drift.

## Scope, and why the block demos are the exception

The same `FAQPage` treatment then rolled out across the demo library: the Motion Gallery design pages (intro + FAQ), every per-shortcode demo page and every Animation Engine module page (a 5-question FAQ each — two answers specific to that element or module, three shared-but-accurate ones). The shortcode and module pages already carried rich prose (a hero descriptor plus per-variant demo sections), so they got the FAQ alone rather than a second intro that would only repeat the hero.

The one category deliberately left out is the **block** demo pages (`/blocks/<slug>/`). Each is a near-duplicate of its matching shortcode page — the same element, rendered through the same server-side code, shown as a Gutenberg block — living on its own indexed URL. Giving it the shortcode's FAQ would publish near-identical `FAQPage` content on two URLs per element, which is the very duplicate-content trap this decision set out to avoid. The block pages keep their own distinct SEO titles and descriptions; they do not get FAQ schema. (If a block-specific need ever arises, the answer is block-flavoured questions — "add it in the block editor", "block vs shortcode" — not a copy of the shortcode set.)
