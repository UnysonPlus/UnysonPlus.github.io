---
slug: text-styles-drop-literal-class-field
title: Why the Text Styles "Class" field was removed once presets surface their own class
authors: [jon]
tags: [theme-settings, typography, css, convention]
date: 2026-12-10
description: A new per-preset class chip shows each component preset's emitted class beside its Name, live and click-to-copy. That made the Text Styles literal-class field — which let a style emit a class like .display-1 — redundant and able to disagree with the chip, so it was removed; every Text Style now emits .font-{slug} from its name.
---

**The question:** Theme Settings → Components now shows a **class chip** beside every preset's Name
field — the exact class that preset emits (`.text-primary`, `.btn-success`, `.font-display-1`,
`.section--alt`…), live as you type and click-to-copy. Text Styles also carried a separate **Class**
field that let a style emit a *literal* class (e.g. `display-1`, to override Bootstrap's `.display-1`)
instead of the auto-derived `.font-{slug}`. With the chip now surfacing the class, is that field still
worth keeping?

<!-- truncate -->

**Context.** The chip reads each preset's name and shows the class it produces. For Text Styles that is
`.font-{slug}`. But a style with its Class field filled actually emitted the *literal* class — so the
chip showed `.font-display-1` while the style really produced `.display-1`. The box title showed one
class and the chip the other. The field was a genuine capability (a literal class can override a
framework utility by name), but it was also the one preset field whose output the chip could not
describe truthfully.

**Options considered.**

- *Keep the field, make the chip reflect it* — show the literal class when the Class field is set, else
  `.font-{slug}`. No behaviour change; keeps the override. But it keeps two ways to name one style's
  class, and the chip's value becomes conditional on a second field most people never touch.
- *Remove the field; every Text Style emits `.font-{slug}` from its name.* Simpler and consistent with
  every other preset library (none of which has a literal-class escape hatch). Cost: the six default
  styles change their emitted class (`.display-1` → `.font-display-1`, `.lead` → `.font-lead`), so any
  content that referenced the old literal class must use the new one; and overriding a framework utility
  by name is no longer possible from this field (it can still be done in Misc → Custom CSS).

**Decision.** Remove the Class field. Every Text Style's class is `.font-{slug}`, derived from its name,
exactly as the chip shows. A legacy `class` value in saved data is ignored by the CSS generator; the
default styles keep their names and become `.font-display-1` … `.font-lead`. Shipped in core 3.0.81
(CSS schema 30, which regenerates the stylesheet).

**Why.** A design-token layer is easier to trust when a preset's class is a single, predictable function
of its name, shown right there on the chip — no second field, no case where the label and the real class
disagree. The literal-class override served one niche (beating a framework utility by name), which Custom
CSS still covers, and it was the only thing standing between the chip and always telling the truth. The
back-compat cost is real but bounded to Text Styles that used the field, and the change is a clean
schema bump rather than a silent drift.
