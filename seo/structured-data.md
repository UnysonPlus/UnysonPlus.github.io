---
sidebar_position: 6
title: "Structured data"
sidebar_label: "Structured data"
description: "The schema.org graph Unyson+ SEO emits: site identity, the home page, breadcrumbs, what each content type is, authors, FAQs, products and software."
---
# Structured data

Meta tags describe a page. Structured data describes what the site and its contents **are** —
which is what produces a knowledge panel, a proper site name in results, an author byline and
breadcrumbs instead of a bare address. It is also what AI answer engines read to know who is behind
a page.

<img src="/img/seo/seo-structured-data.png" alt="The Structured data settings: site identity and what each content type is" width="1644" />

The extension publishes one JSON-LD `@graph` per page. A single connected graph rather than a
pile of separate blocks, because the connections are the useful part:

- The page's `publisher` **references** your identity node instead of repeating it.
- Every author gets a stable `@id`, so the same writer across twenty posts is **one entity**
  rather than twenty unrelated names — which is what lets a search engine accumulate a
  reputation for them at all.
- The page declares itself `isPartOf` the website, and points at its [breadcrumb trail](#breadcrumbs).

Everything in the graph is read from the same resolution chain as your meta tags. The
headline is the resolved SEO title, the description is the resolved meta description, the
image is the one your share card uses. They cannot drift apart — and structured data that
contradicts the tags beside it is worse than none, because it is the machine-readable copy
and it is the one that gets believed.

:::tip[Already have JSON-LD?]
Structured data written elsewhere (by an SEO specialist or a schema generator) can be pasted in,
site-wide or for one page, and is merged into this graph: see [Custom schema](./custom-schema.md).
:::

## Site identity

Under **Unyson+ → SEO → Structured data**, say whether the site represents **an organisation** or
**a person** — a freelancer, author or consultant. The whole graph is built around whichever
you choose.

Then the details worth stating explicitly rather than having guessed: name (when the legal or
brand name differs from the site title), an alternate name people also search for, a
description of the organisation rather than the website, a logo, and contact details.

Your [social profiles](./settings.md#social) become `sameAs` here — the property that tells a search
engine which accounts are genuinely yours. Only full URLs are published: a bare handle is
dropped rather than emitted, because `sameAs` only means anything if every entry resolves.

## The home page and the posts page

When the site uses a page as its home page (Settings → Reading), that page gets its own **WebPage**
record beside the WebSite one, with its title, description and share image, and `about` pointing at the
[site identity](#site-identity): the home page is about you. The posts page (the blog index) is published
as a **CollectionPage**, a page that lists other pages. Neither carries a byline.

Anything set in the home page's own [Structured data box](#products-events-recipes-software-and-branches),
and the questions of an FAQ accordion on it, join the home page's record too.

## Breadcrumbs

Every page and post publishes a **BreadcrumbList**: where it sits in the site, from the home page down
to the page itself. Search engines can then show the path (*Home › Services › Web design*) in a result
instead of the bare address.

The trail is built from the content itself, so it works whether or not your design shows a breadcrumb
trail:

| The page is | Its trail |
| --- | --- |
| A page with parent pages | Home › each parent › the page |
| A blog post | Home › the posts page › the post (the posts page only when the home page is a static page) |
| An item of a custom content type with an archive | Home › the archive › the item |
| Anything else | Home › the page |
| The home page | No trail |

Each name is the page's title; the home page is called *Home*. Unpublished parents are skipped.

Switch it off under **Unyson+ → SEO → Structured data → Breadcrumbs**. Developers can change the
trail with the `fw_seo_schema_breadcrumbs` filter (a list of `[name, url]` pairs, home first) and
the home page's name with `fw_seo_schema_breadcrumb_home`.

:::note[With the Breadcrumbs element]
The [Breadcrumbs extension](/extensions/breadcrumbs) draws a visible trail and can mark it up too.
While this setting is on, the element leaves the markup to the graph on single pages and posts, so a
page never carries two trails that disagree. It still marks up archives, which have no trail here.
:::

## What each content type is

Each content type chooses what it publishes as: *Web page*, *Article*, *Blog post*, *News
article*, or *No structured data*.

The list is deliberately short. schema.org defines hundreds of types, most of which no search
engine treats differently, and a long dropdown invites picking something specific and wrong.
*News article* in particular is a claim to be a news publisher, which is a claim search
engines check.

A **Web page** carries no byline and no publisher, because most pages have neither in any
meaningful sense. Putting an author on a contact page is a small lie that a rich result will
happily repeat.

### Headline and author

<img src="/img/seo/seo-schema-types.png" alt="The 'What each content type is' box: for each content type, its type, its headline (The SEO title or The page title) and its author (The person who wrote it or The site itself)" width="1644" />

An *Article*, *Blog post* or *News article* also publishes a **headline** and an **author**. Each
content type has two settings for them, beside its type:

| Setting | Default | The other choice | When to switch |
| --- | --- | --- | --- |
| **Headline** | *The SEO title* | *The page title (its H1)* | The heading visitors see differs from the title written for search results, and the structured data should match the page. |
| **Author** | *The person who wrote it* (their own `Person` record, linked to their author page) | *The site itself* | The content is written in the name of the business: "By the … team". The author then points to the [site identity](#site-identity), the same record as the publisher, and no `Person` record is published for the writer. |

Both defaults keep the output the extension has always had, so nothing changes until you switch
one. Neither setting does anything while the type is *Web page* or *No structured data*.

**Author names.** WordPress sets a new account's public name to its **login**, and many sites never
change it. A login printed in the structured data gives readers a name they would not recognise and
gives anyone guessing passwords half of what they need. So when an author's display name is their
login, the graph uses their first and last name, then their nickname, and failing both the site's own
name. [Site health](./reports/site-health.md) lists the accounts this affects: fill in a name under
**Users → Profile** and choose it in *Display name publicly as*, since the theme may still print the
login on the page.

**Dates.** An article publishes the post's published and last-modified dates. A post written ahead and
scheduled was last saved *before* it went out, so its modified date never reads earlier than its
published date.

If the site identity is replaced by a pasted business record ([Custom schema](./custom-schema.md),
*It replaces the site identity*), "the site itself" points to that record: author and publisher
both carry its `@id`.

**Example: travel guides on a villa's site.** A *Guides* post type, set to *Article*, headline *The
page title (its H1)*, author *The site itself*. Every guide then publishes an `Article` whose
headline is the guide's H1, whose dates are the post's published and modified dates, whose image
is its featured image, and whose author and publisher are the villa's own record, with nothing to
fill in per guide.

:::note
The **WebSite** node is emitted only on your home page and the posts page. Repeating it on every
URL just makes every page claim to be the site. It carries no search box: Google retired the
sitelinks search box in November 2024, and the markup only led crawlers to fetch fake search
addresses.
:::

:::note[The old "hentry" class]
WordPress adds the class `hentry` (from hAtom, an older tagging scheme) to every post and page. A
structured-data validator reads it as a second item and reports *"hentry is not a type defined by
schema.org"*. While structured data is on, the extension removes that class from the page, since the
graph already describes the page. Switch structured data off and WordPress's class comes back.
:::

## FAQ data

Switch on **FAQ Rich Snippet (Schema)** on an [accordion element](/shortcodes/interactive-elements/accordion)
and its questions and answers join this page's graph: the page becomes a `WebPage` **and** an
`FAQPage`, with each item as a `Question` and its content as the `Answer`. Several FAQ accordions on one
page are combined, and a question asked twice is listed once.

The accordion then leaves out the separate FAQ block it used to print, so the questions are published
exactly once. Without the SEO extension, or on a content type set to publish no structured data, the
accordion prints its own block as before, so they are never dropped either.

Use it only on a real list of questions and answers. Google shows FAQ results mainly for well-known
government and health sites now, so treat it as accurate description rather than a guaranteed
expandable result.

## Authors: expertise and profiles

<img src="/img/seo/seo-author-profile.png" alt="The 'Author profile for search engines' fields on a user's profile: job title, areas of expertise and profiles elsewhere" width="1672" />

Each author is already one `Person` across all their posts. On **Users → Profile**, under **Author
profile for search engines**, authors can add what search engines' guidelines ask about expertise and
experience:

| Field | Published as |
| --- | --- |
| **Job title** | `jobTitle` |
| **Areas of expertise** (comma-separated) | `knowsAbout` |
| **Profiles elsewhere** (one address per line) | `sameAs`: their social and professional profiles, an author page on another publication |

It is published with every article they wrote. Only `http://` and `https://` addresses are used.

## Local business

<img src="/img/seo/seo-local-business.png" alt="The Local business box: kind of business, address, map position, price range and opening hours for each day" width="1644" />

For a business people visit or call, choose its **Kind of business** under **Structured data → Local
business**. The site's organisation is then described as that kind of business (a `Restaurant`, a
`Dentist`, a `Plumber`… or plain `LocalBusiness`) with:

- its **address** and **map position** (latitude, longitude);
- its **price range** (`££`, `$$$`);
- its **opening hours**, one field per day: `09:00-17:00`, `12:00-15:00, 18:00-22:00` for a break,
  `9am-5pm`, `24 hours` or `closed`. Days with the same hours are combined, and a day left empty is
  simply not stated.

That is what produces the opening-hours line, map pin and directions link beside a search result. The
name, phone, email and logo come from **Site identity** above.

The [Business Info element](/shortcodes/components/business-info) uses these details for any field
left empty on the element itself, so the page and the structured data say the same thing.

## Products, events, recipes, software and branches

<img src="/img/seo/seo-structured-data-box.png" alt="The Structured data box on a post set to Recipe: preparation and cooking times, servings, course, cuisine, ingredients and steps" width="1372" />

The richest results need real per-page details. Each page has a **Structured data** box; choose what
the page **is** and fill in its fields:

| This page is a | Fields | Needed before it is published |
| --- | --- | --- |
| **Product** | name, brand, SKU, price, currency, availability, average rating and number of reviews | a price, or a rating |
| **Event** | name, start and end, in person / online / both, venue and address, online address, ticket price, status (on, postponed, rescheduled, cancelled) | a start date, and a venue or online address |
| **Recipe** | name, preparation and cooking minutes (the total is worked out), servings, course, cuisine, calories, ingredients and steps (one per line), keywords | the ingredients and the steps |
| **Software or app** | name, whether it is installed or runs in the browser, category, what it runs on, price (0 when free), currency, current version, download address, licence address, average rating and number of ratings | a price (0 for free software), or a rating |
| **Business location** | kind of business, address, phone, map position, hours per day | an address |

Until the required fields are filled, the box says what is missing and nothing is published: a
half-filled entry earns no rich result and can earn a warning. Once complete, it says *Published with
this page*, and the entity joins the graph as what the page is about. The page's title, description and
image are used unless a name is given.

- **Ratings must be real reviews from customers.** Made-up ratings break search engines' guidelines and
  can cost the whole site its rich results. A rating with no review count is not published.
- **Software or app** publishes a `SoftwareApplication` (a plugin, a desktop or phone app), or a
  `WebApplication` when *It runs* is *In the browser*. Its publisher is your site identity. Use it on the
  page that presents the program: often the home page, a download page or a pricing page.
- **Business location** is how a business with several branches describes each one: a page per branch,
  each with its own address and hours, linked to the business as a whole (`parentOrganization`). Place a
  [Business Info element](/shortcodes/components/business-info) on the page to show the same details.
- The box is not added to WooCommerce products, which describe themselves.
- Who can see and edit it follows [Access and removal](./access-and-removal.md).
