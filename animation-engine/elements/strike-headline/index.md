---
sidebar_position: 12.5
title: Strike to Headline
slug: /strike-headline
description: A dense passage is struck out word by word as visitors scroll, and the few words you keep grow into the page's heading.
---

# Strike to Headline

:::info[This element is a download]
Open **Library** above your page, then **Shortcodes**, and click **Download** on Strike to Headline in the **Animation Engine** group.
Sites that already use it keep it. See [Elements you can download](/page-builder/shortcodes-library#elements-you-can-download).
:::

A dense passage fills the screen. As the visitor scrolls, a pen line runs through it word by word and the struck words
fade. The few words you keep stay, then move together and grow into the heading. Scrolling back undoes it.

It suits anyone whose work is making something complicated simple: lawyers, accountants, editors, insurers, software.

*Needs Animation Engine 1.6.14 or later.*

Try it on the **[live demo page](https://demos.unysonplus.com/animation-engine/strike-headline/)**.

## Add it

Builder palette → **Animation Engine** → **Strike to Headline**. Put it in a full-width section or Flexbox with no top or
bottom padding, so it can take the whole screen.

1. Paste the full text into **Passage**.
2. Put the words to keep in double square brackets: `[[Before]] the expiry of the period, … [[you]] shall … [[sign,]] seal
   and deliver … not thereafter [[ask]] … from [[us.]]`
3. Read in order, the kept words are the heading: *Before you sign, ask us.* Punctuation inside the brackets stays with
   the word.
4. Set **Heading tag** to H1 when this opens the page.

## Content

| Option | What it does |
| --- | --- |
| **Passage** | The whole text, with the kept words in `[[ ]]`. About 60 to 120 words works best: shorter looks empty, longer gets small on phones. |
| **Heading tag** | H1, H2 or H3. |
| **Heading lines** | Where the heading breaks. Type it with a new line at each break. Only the breaks are used; the words always come from the passage, so the two can never disagree. |
| **Heading lines on phones** | The same for phones. Shorter lines let the words be bigger. Empty = same as above. |
| **Text below**, **Button**, **Button link**, **Button style** | Stay at the bottom of the screen the whole time, so nobody has to scroll to the end to act. |

## Look

| Option | What it does |
| --- | --- |
| **Passage size** | In px. 0 = as large as fits the screen. A passage that would not fit is made smaller by itself. |
| **Heading size** (computers, tablets, phones) | In px. 0 = as large as fits, up to about a third of the screen's height a line. |
| **Space at the top** | Room for a header that sits over this screen. |
| **Passage**, **Struck words**, **Pen**, **Heading** and **Marker** colours | Your theme colours or any other. Empty ones follow the text colour. |
| **Pen thickness** | In % of the letter size. |
| **Marker behind the kept words** | A highlighter mark behind each kept word. Turn it off for plain words. |

The heading uses your theme's heading font, the passage its body font.

## Motion

- **Length**: in screens. 3 means the words stay in place while the visitor scrolls two more screens. A longer passage reads
  better with 4.
- **Marker swipes in**: when it first comes into view, the marker is drawn over the kept words one after another.

## Good to know

- The heading is always in the page as real text, so search engines and screen readers get "Before you sign, ask us." and
  not the passage, which is hidden from screen readers as decoration. Put anything people must be able to read elsewhere on
  the page too.
- With reduced motion, without JavaScript and in the Live Editor, the finished heading shows in a block of its own height,
  with nothing pinned and no empty screens.
- One per page is enough. It takes the whole screen and the visitor's full attention.
