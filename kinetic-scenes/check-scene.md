---
sidebar_position: 13
title: Check scene
description: What Kinetic Scenes' Check scene measures — readability, layout, timing and motion craft, plus the rules for video — and how its one-click fixes work.
---

# Check scene

The **Check** tab measures the scene while you work, against timing and layout rules from professional motion design. The
badge on the tab counts the warnings. Click an item to select the layer or clip it is about; most items have a one-click
**fix**, and **Apply all** runs every sure fix at once. **Fix with AI** sends the list to AI assist.

<img src="/img/kinetic-scenes/check.png" alt="The Check tab" width="340" />

The AI follows the same rules when it builds a scene, so a scene it makes starts close to clean.

## Reading

- **Long enough to read:** text must stay fully visible for its reading time (about 0.3 s a word, 0.8 s at least). Fix:
  hold it longer. Words the voice is saying at that moment are read by ear, so they only need to stay up while said.
- **Big enough:** text must be at least 12 px at the narrowest width each layout covers (for a video, the width it is seen
  at on a phone). Fix: the size that reaches 12 px on that layout.
- **Typing a headline** letter by letter reads slowly; typing suits small text. Fix: Rise instead.

## Layout

- **Inside the safe area** on every layout, so trimming the stage never cuts it off.
  Layers inside a group that pans (a group with Keyframes moving it, like a [line chart](./line-charts.md) following
  its tip) are skipped here, because they are seen where the pan carries them; **Check the layout** measures them where
  they really are.
- **Text on text:** two text layers overlapping while both are on screen.

### Check the layout

The rules above work from the scene file. **Check the layout**, at the top of the Check tab, measures the stage itself.
It plays to the moment each part of the scene has fully landed (everything in, nothing leaving yet, nothing still
arriving), measures what is drawn there, then puts the playhead back. It finds:

- **Words on words**, measured on the letters you can actually see (not on the layers' boxes).
- **Words crossing a panel's edge**, or touching it with no room inside. A panel is a shape with a visible edge: an
  outline or a solid fill. Soft glows and faint washes don't count.
- **A tick far from its words.**
- **A list with uneven gaps** between its lines, and **a list off-centre** under a centred heading above it (lists inside
  a panel, like a menu, are left alone).
- **Words off the stage.**
- **A lonely word:** a headline that wraps and leaves one word alone on its last line.

With the [AI Dev Kit](./ai.md) running, the button also **looks at the finished picture**. It plays the scene, picks
the moments when each text is up and still, and photographs them with and without the words. What the words add to the
picture is what a viewer can see of them, so it works over any photo, footage or gradient:

- **Words too faint:** their colour is too close to what is behind them. Large words should reach a contrast of 3 to 1
  and small ones 4.5 to 1. Clearly hard to read is a warning; a little faint is a note. A shadow or an outline that
  helps counts.
- **Words hidden** behind another layer, wholly or partly.
- **Promises that are not kept**, followed frame by frame (see [Must be seen](#must-be-seen)).
- **A picture that stands still** (videos of 8 seconds to 3 minutes). With the words hidden, the picture is sampled
  every half second. A still stretch of 6 seconds or more, where only the words change, is a note, and 9 seconds or
  more is a warning: viewers of a short video expect something new every 3 to 5 seconds. A moving shot (footage, a
  camera move) gets longer: a note from 9 seconds, a warning from 12.
- **Beats that all look alike** (videos of 15 seconds or more). When three or more beats show the same picture behind
  the words, and they fill most of the video, it reads as text on one background: a warning from three quarters of the
  time, a note from 60%. A hook card and an end card on the same wall around beats with their own pictures are fine.
- **Letters cut off** (every scene). Where each word's letters really reach (from the font's own shapes) is compared
  with the clip round them while the text is up: the word mask of a Rise reveal, which leaves 0.6em above a line but
  only 0.14em below it, or a box that hides what overflows. The tails of g, p and y, the marks under letters (the dot
  under the Vietnamese Ị, a cedilla) and accents on capitals are the usual victims, with a line height under about 0.9
  and after a translation. A cut of 8% of the letter size or more is a warning, a smaller one a note. Give the text
  more line height, set the Rise's mask off, or make the box taller. From player 0.0.93 the Rise lifts its mask once
  the last word has landed, so this only affects scenes on an older player (a Kinetic Scene element on a site keeps
  the player it was made with until you update it).
- **Layers that draw nothing** (every scene). While the scene is played through, every WebGL shader that is compiled
  is watched, along with the player's own warnings. Each of these is a warning on its layer, because the layer is
  blank and nothing else says so:
  - *A shader that does not compile or link* (usually in custom code an AI wrote): the message quotes the compiler's
    first error line, such as `'vUv' : undeclared identifier`.
  - *Custom code that stops with an error*, quoted (for example `ReferenceError: THREE is not defined`).
  - *A 3D layer that could not be built* (a model file that would not load, for example).
  - *WebGL refused* (the computer gave none: turn on hardware acceleration, or render elsewhere) or *lost* (too many
    3D layers or effects on screen at once).

  A canvas outside every layer (the Painted look draws on one shared canvas off-screen) is named as such.
- **Too heavy to play smoothly** (every scene, when the computer has a graphics card). The scene is played live and
  every frame is timed against 60 frames a second (16.7 ms a frame). Each second of the scene whose frames take half
  again as long or more is heavy; next-door heavy seconds are joined into a stretch, and the worst three are listed
  with their frame rate. To find the cause, the worst stretch is played again with each layer on screen then taken
  out in turn: the layer whose removal speeds it up most is named, or the message says it is everything together.
  - *A web scene* plays live for its visitors, on phones slower than your computer: a stretch at half the frame rate
    or less is a warning, a lighter one a note (a phone is likely to stutter there). The whole scene is played, up to
    30 seconds.
  - *A video* is rendered frame by frame, so the file never stutters: only a stretch at half the frame rate is
    reported, as a note (the preview stutters and the export takes longer). Eight 2-second pieces spread over the
    video are played.

  Lighten the layer it names: smaller, fewer particles or effects, less blur, or keep it off screen at that moment.
  Without a graphics card every frame is slow, so the check is skipped.
- **Fonts** (every scene). Each text and caption is checked against the font it asks for:
  - *A font that isn't loaded* (not in the scene's fonts and not on the computer) or *whose link failed*: a warning,
    because the text shows in a fallback font. Add the font with its stylesheet link, or fix the link.
  - *A font that only this computer has*: a note. The video renders fine here, but on another computer or a web page
    the text falls back. Common fonts such as Arial or Georgia are not reported.
  - *A weight the link lacks* (you set 800, the link only has 700): a note saying the weight shown instead. When there
    is no bold at all and the browser fakes one, the letters look smudged, so that is a warning.
  - *An italic the link lacks*: a note (the browser slants the letters itself).
  - *Letters the font has no glyph for*: a warning naming them. This is the usual trouble after translating a scene,
    for example Vietnamese letters such as ế in a font made for Western languages: those letters come from another font
    and stand out. Pick a font that covers the language. A sign the font lacks (an arrow, a tick) inside a sentence is
    a note; a text that is only a sign, like a lone ✓, is treated as an icon and not reported.

<img src="/img/kinetic-scenes/check-picture.png" alt="Check scene listing a text too faint against its background and a price that arrives too late" width="338" />

A short video takes about 10 to 50 seconds to look at. A video is checked in the shape it is made in; a web scene in its
widest layout and on a phone. Words still arriving, leaving or being wiped on are left alone, so a clean scene shows
nothing here. Without the kit, the Studio makes the other checks and says this one was skipped.

Each item says when it was measured. **Show at** jumps the playhead there and selects the layer. It checks the screen
size the stage is showing, so switch layouts and run it again for each one. **Fix with AI** sends these items too.

The AI Dev Kit runs the same measurements: `check` (and the `scene_check` tool for agents) lists everything above, and
`check --quick` skips looking at the picture; `stills` renders one frame of each part at that moment and lists what it
measured, and AI assist's **Look and fix** fixes every item before looking at the frames itself.

## Timing and motion

- **Clips fighting:** two moving clips on one layer at once. Fix: start the second when the first ends.
- **Nothing moves** for more than 1.5 s. Fix: a slow float on the biggest text that is on screen.
- **Vanishing:** a layer that disappears in a single frame with nothing taking its place. Fix: fade it out. A hard cut,
  where several layers change together, is left alone.
- **Slow entrances:** text and reveals over about a second read as slow. Fix: make them 0.8 s.
- **Too many transitions:** more than three kinds feels like a template sampler.
- **Same act twice:** two acts in a row that arrive the same way with the same layout.
- **Identical entrances:** three or more layers entering with the same preset and timing; vary them for a lead and a
  rhythm.

### Sound effects tied to motion

A sound effect works when it lands on the thing it goes with; a little off, it sounds like a mistake. A sound attached
to a clip (the clip's **Sound** in the Inspector) follows the clip wherever it moves, so it is never off. A sound placed
on the audio track by itself does not, and a timing change elsewhere leaves it behind. Check scene looks at each of those
against the moves of the scene: a clip starting, a clip landing, a layer cutting in.

- **Off its move:** within 1.2 s of a move but not on it (more than 0.15 s away). A hit (impact, thud, chime, riser and
  the like) is lined up by its loudest moment, not its first sound. A whoosh, swish, slide or riser goes with the start
  of a move; other sounds may also go with its end. Fix: **Move it to 2.6 s**, onto the move.
- **Nothing moving:** no move within 1.2 s. Fix: **Remove the sound**, or put it on a move yourself.
- **The wrong sound for the move:** an exit's whoosh (`whoosh-out`) on an entrance, or a landing hit on an exit that
  does not play at its end. Fix: the preset's own suggested sound.

Left alone on purpose: the landings that a physics drop adds (they follow the simulation), long or looping beds, two
sounds started together to make one bigger hit, and quick runs of soft pops or ticks. These are notes (blue), not
warnings: run on 188 finished scenes with sound, it reported nothing.

## Must be seen

A scene changes many times, by hand and by AI, and an edit in one place can quietly push something else off its time.
**Must be seen** (Inspector, for any layer or group) says what has to stay true of the layers that matter: the headline,
the price, the call to action.

<img src="/img/kinetic-scenes/must-be-seen.png" alt="The Must be seen section of the Inspector" width="338" />

| Field | The promise |
|---|---|
| **On screen by** | Fully there by this second of the scene. |
| **Stays at least** | Fully on screen for at least this many seconds in a row. |
| **Gone by** | Off the screen by this second. |
| **Never cut off** | No part of it outside the picture. |

All four are optional. A promise moves nothing by itself: when a change breaks one, Check scene shows a warning, and
the timing ones have a fix (**Bring it in 0.8 s earlier**, **Hold it 0.2 s longer**).

**Example.** The price in an ad must be up by 3 seconds and stay for 2. Set **On screen by** to 3 and **Stays at least**
to 2. If you later lengthen the opening and the price slides to 3.8 s, the Check tab says so at once.

In the scene file it is a layer's `expect`:

```json
{ "id": "price", "type": "text", "text": "Loaves from $6", "expect": { "inBy": 3, "hold": 2, "inFrame": true } }
```

`inBy`, `hold` and `goneBy` are seconds of the whole scene; `inFrame` is true or left out. Ask your AI for it in plain
words: "the price must be on screen by 3 seconds and stay for at least 2".

## Video

In [video mode](./video.md#checks-for-video): the hook by two seconds, words under the app's covered areas, captions for
a voice-over (fix: add captions), the platform's length, playing once (fix: play once), idle floating, an empty frame at a
cut (fix: start the next act as the last leaves), the movement carried across each cut (fix: arrive from the matching side)
and one main direction for the whole video.

## 3D weight

A scene with 3D layers shows a line at the top of Check scene with its **3D weight**: about how many triangles its 3D
layers draw, how much graphics memory their textures take, and how big the model files are. The numbers are read from
the glTF / GLB files themselves (a mesh placed twice counts twice), without loading them in 3D. A web scene plays on
phones too, so past this budget the line becomes a warning:

| | A web scene should stay under |
|---|---|
| Triangles, all 3D layers | 300,000 |
| Triangles, one model | 150,000 |
| Texture memory | 96 MB |
| Model files | 12 MB |
| A texture's longest side | 2,048 px (phones may not show bigger ones) |

A model over its own limit is listed on its own, and selecting the warning selects its layer. The 3D layer's settings
also show each model's weight as soon as you load it ("This model: 12,345 triangles, 2 textures (largest 1024 px),
1.2 MB"). A video scene shows the numbers without warnings, since it renders frame by frame. Lighter models (Decimate
in Blender, or ask your AI agent to rebuild it lighter), 1,024 px textures and fewer 3D layers bring a scene back under.

## Thin lines under a moving camera

When the scene's camera pans or zooms, a line or an outline thinner than **0.15 units** (under a pixel on a phone)
lands on different pixels every frame and shimmers. Check scene lists each one, with **Make it 0.2 units** as the fix.

## Lists

Issues on a list's copies belong to the list: they are reported once, on the list, and fixed in its item.
