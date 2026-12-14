---
sidebar_position: 7.75
title: "Pages for AI agents: llms.txt and Markdown copies"
sidebar_label: "Pages for AI agents"
description: "Unyson+ SEO gives AI assistants a plain-text map of your site (llms.txt) and a text-only Markdown copy of every page, so they read your words and not your markup."
---

# Pages for AI agents

When someone asks an AI assistant about your business, the assistant reads your pages the way a
crawler does. A page made with a page builder is mostly markup: a few hundred words inside hundreds of
kilobytes of HTML. The assistant has to dig the words out, and may get them wrong.

The SEO extension gives it two shortcuts, both on by default:

- **`llms.txt`**: one plain-text list of your pages and recent posts, each with its description. A map
  of the site, read in one request.
- **A Markdown copy of every page**: the page's words, headings, links and lists as plain text, at
  the page's own address with `.md` on the end.

<img src="/img/seo/seo-ai-agents.png" alt="The AI agents box on the robots.txt settings: a switch for llms.txt and a switch for the Markdown copy of every page" width="1644" />

Both switches are in **SEO → robots.txt → AI agents**.

## llms.txt

The site answers `https://your-site/llms.txt` with:

- the site's name;
- a summary line: the [site identity's description](./structured-data.md#site-identity), or the
  site's tagline when there is none;
- **Pages** (up to 50, in menu order) and **Recent posts** (the newest 20), one line each:
  the title, its address and its description.

```text
# Harbour Dental

> A family dental practice in Portside, open six days a week.

URL: https://example.com/

## Pages
- [Treatments](https://example.com/treatments.md): Check-ups, hygiene, fillings and whitening, with prices.
- [Contact](https://example.com/contact.md): Opening hours, the address and how to book.
```

The description is the one you **wrote**: the page's SEO description, or its excerpt. Automatic
descriptions are left out, because on a built page they are often button labels and dates. A page with
neither is listed by its title alone.

With Markdown copies on, each line links to the page's copy; with them off, to the page itself.

`robots.txt` gets a comment that points to the file, which you can see in the
[robots.txt preview](./robots-txt.md).

## Markdown copies

Every page, post and public content type gets a copy at its own address with `.md` in place of the
last slash:

| Page | Its Markdown copy |
| --- | --- |
| `https://example.com/pricing/` | `https://example.com/pricing.md` |
| `https://example.com/docs/getting-started/` | `https://example.com/docs/getting-started.md` |
| The home page | `https://example.com/index.md` |

The copy holds the page's content only: no header, footer, menus, scripts or styles. It starts with
the page's description (when you wrote one) and its address, then the content:

```markdown
> Check-ups, hygiene, fillings and whitening, with prices.

URL: https://example.com/treatments/

# Treatments for the whole family

Book a check-up online, or call us on 01234 567890.

## What we offer

- ### Check-ups
  A full examination, with X-rays when they are needed.
- ### Hygiene
  A scale and polish with our hygienist.

[Book online](https://example.com/book/)
```

### What is kept and what is left out

| In the page | In the copy |
| --- | --- |
| Headings, paragraphs, bold, italic | The same, in Markdown |
| Links | Kept, with full addresses. A link to `#` keeps only its words |
| Lists, quotes, code, simple tables | Kept |
| Pictures with alt text | Kept, as the alt text and the picture's address |
| Pictures with no alt text | Left out: they are decoration |
| Forms, videos, maps and other embeds | Left out |
| Scripts and styles | Left out |

A page with a title of its own (a post, say) starts with that title as its heading. A built page that
already has a top heading is not given a second one.

### How an agent finds the copy

- Each page names its copy in its `<head>`:
  `<link rel="alternate" type="text/markdown" href="https://example.com/pricing.md" />`.
- `llms.txt` links to the copies.

### It cannot compete with your page

A copy is sent with `X-Robots-Tag: noindex` and a `Link` header that names the page as the original
(`rel="canonical"`), so search engines never list the copy in place of the page.

### Why a separate address

Another way to offer Markdown is to answer the page's own address differently when the request asks
for Markdown. A page cache or CDN in front of the site keeps one copy per address, and could then hand
the Markdown to a person's browser. A separate address cannot be mixed up, and works with any cache.

## Pages that are always left out

A page gets no line in `llms.txt` and no Markdown copy when:

- search engines are told not to index it (the page's own [*No index*](./per-page.md), or its content
  type's);
- it is password-protected, or not published;
- it is a WooCommerce cart, checkout or account page.

Its `.md` address answers "not found".

## Limits

- **Markdown copies need permalinks other than Plain** (Settings → Permalinks). With Plain permalinks
  the switch does nothing; `llms.txt` still works and links to the pages.
- **A copy is the content area only.** Text in the header, footer or a sidebar is not in it.
- **Lists of posts, shop pages and other archives have no copy**, only single pages and posts. A home
  page set to "Your latest posts" has none either.
- **Copies are rebuilt when the page is saved, and at most every 12 hours.** A page that shows changing
  content (the latest posts, say) can be up to 12 hours behind in its copy.
- **Some servers answer `.md` addresses themselves** and never pass them to WordPress. If
  `/index.md` shows your server's "not found" page while the switch is on, ask your host to send
  unknown `.md` addresses to WordPress, as it does for pages.
- **Whether an AI tool uses them is up to the tool.** Both are conventions, not standards every
  assistant follows. They cost nothing to offer.

## Moving from the theme's llms.txt

Before SEO 2.0.75 the Unyson+ theme wrote `llms.txt`. The extension now does, and the theme's version
was removed in theme 2.6.79. Nothing needs doing: the address is the same, and a site with an older
theme gets the extension's file. A site that runs the theme **without** the SEO extension no longer
has an `llms.txt`.

## For developers

| Filter | What it changes |
| --- | --- |
| `fw_seo_markdown` | A page's Markdown copy before it is sent (`$markdown`, `$post`). |
| `unysonplus_llms_txt` | The whole `llms.txt` text. |
| `unysonplus_llms_txt_skip` | Return `true` to leave a page out of `llms.txt` and give it no copy (`$skip`, `$post`). |

`FW_SEO_Agents::markdown_url( $post )` returns a page's copy address (an empty string when it has
none), and `FW_SEO_Agents::to_markdown( $html )` converts any HTML.
