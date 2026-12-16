---
sidebar_position: 9
title: Global Templates
---

# Global Templates

A **Global Template** is a reusable, **synced** Section or Column. Drop it on as many pages as
you like, and editing it once updates every page that uses it — because each instance is a live
**reference** to a [Snippet](./snippets.md), not a copy.

This is different from a local **Template** (the existing *Save as Template* → *Load Template*),
which inserts an independent copy each time.

:::tip[💡 Web dev tip: one source of truth beats copy-paste]
Copying the same section onto twenty pages means twenty places to fix later when a phone number or
CTA changes — and it's easy to miss one. Developers solve the same problem in CSS with custom
properties (`--brand-color: …`): define a value once, reference it everywhere, and one edit updates
every use. A Global Template does that for content instead of a single value. [MDN: Using CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
:::

## Save a Section or Column as a Global Template

In the Page Builder, hover a **Section** or **Column** and click its **Save as Template** icon.
In the dialog, turn on **Save as Global Template** and give it a name.

<img src="/img/global-templates/save-as-global.png" alt="The Save as Template dialog with the Save as Global Template switch turned on" width="750" />

Saving creates a **Snippet** of the matching kind (Section or Column). You can also build one from
scratch under **Snippets** and set its **Template Kind** — see [Snippets](./snippets.md).

## Insert a Global Template

Click **Library** above the builder, open the **Templates** tab and pick **My Templates**. Your global
templates are listed first, with a violet **Global** label, followed by the copies you saved.

<img src="/img/global-templates/library-my-templates.png" alt="The Library's My Templates list: two global templates with a violet Global label and Insert, Edit and Delete, then a saved copy with Export" width="1220" />

**Insert** adds a **synced reference**:

- A **Global Section** goes to the end of the page (just like a Section).
- A **Global Column** goes into the last Section as a real column, so it keeps its width and sits in a
  row alongside other columns. If the page has no Section yet, one is made for it.

:::note[Without the Template Library extension]
The **Templates** tab comes from the [Template Library](./template-library/index.md) extension. Without it, open the
builder's own **Templates** menu and pick **Sections** or **Columns**: global templates are there with a **(Global)** tag.
:::

On the canvas a reference is marked with a violet accent and a **GLOBAL** badge, and shows a
preview of its content so you recognize it at a glance:

<img src="/img/global-templates/global-section-canvas.png" alt="A Global Section on the canvas with a GLOBAL badge and a content preview" width="956" />

## Edit a Global Template

Editing the underlying Snippet updates **every** page that references it. Click the **pencil**
(Edit Global Template) on a reference to open its Snippet in the builder, click **Edit** on its card in
**My Templates**, or edit it directly under **Snippets**.

<img src="/img/global-templates/template-kind.png" alt="The Template Kind box on the Snippet editor" width="280" />

## Delete a Global Template

In **My Templates**, click **Delete** on its card. It's moved to **Trash**
(reversible) — pages that reference it simply stop showing it until you restore it.

## The Template Library

All global templates live under **Snippets**, where the **Kind** column and filter let you manage
a large library at a glance.

<img src="/img/global-templates/snippets-list.png" alt="The Snippets list showing the Kind column and filter" width="1298" />

:::note
Global Templates require the **Snippets** extension (it activates automatically). Section and
Column kinds appear in My Templates; **Block** snippets are embedded inside a column with
the Snippet element instead.
:::
