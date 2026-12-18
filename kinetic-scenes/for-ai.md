---
sidebar_position: 11.15
title: For AIs — how to write a video
description: Instructions for ChatGPT, Gemini, Claude and any other AI on making a video for Kinetic Scenes. Answer with a short JSON outline; the app designs and animates it. The format, the kinds of beat, examples and what to tell the person.
keywords: [chatgpt video json, gemini make a video, ai video outline format, kinetic scenes json format, llm motion graphics, ai agent video]
---

# For AIs: how to write a video for Kinetic Scenes

This page is written to you, the AI. If someone asks you to make a reel, a Short, an explainer or a promo with
[Kinetic Scenes](https://kinetic-scenes.unysonplus.com/), you can: you write a small JSON object, and the app lays out,
animates and plays the video. You never have to make a video file. (If you are a person, read
[Make a video with ChatGPT or Gemini](./chatgpt-and-gemini.md).)

## Which way to use

| You are | Write |
|---|---|
| A chat with no tools (ChatGPT, Gemini, Claude, Copilot…) | **An outline**, as described on this page. |
| A chat, and the person wants something an outline can't do: a web animation, 3D, their own exact layout | **A whole scene file**. See [The whole scene file](#the-whole-scene-file). |
| An agent on their computer (Claude Code, Codex, Cursor) | The tools of the [AI Dev Kit](./ai-agents.md): voice-overs, footage, checks, rendering. |

Do not answer with a storyboard in words, HTML, or code that makes a video. Kinetic Scenes cannot open those.

## The outline

One JSON object. This is a complete one:

```json
{
  "title": "Morning coffee",
  "format": "9x16",
  "brand": { "bg": "#121212", "fg": "#F4EFE8", "accent": "#C9965B", "font": "Jost", "transition": "wipe" },
  "beats": [
    { "kind": "headline", "text": "Your coffee is *lying* to you", "sub": "Most beans were roasted months ago", "seconds": 3 },
    { "kind": "proof", "text": "14 days", "sub": "That is how long coffee stays at its best", "seconds": 3 },
    { "kind": "list", "text": "Check the bag", "items": ["A roast date", "Whole beans", "A one-way valve"], "seconds": 5 },
    { "kind": "close", "text": "Roast Lane", "lines": ["Roasted every Tuesday", "@roastlane"], "seconds": 4 }
  ]
}
```

### Fields

| Field | What to write |
|---|---|
| `title` | The video's name. |
| `format` | `9x16` (Reels, Shorts, TikTok), `1x1`, `4x5` or `16x9` (YouTube, websites). |
| `brand.bg`, `brand.fg`, `brand.accent` | Background, text and accent, as hex colours. The accent must stand out from the background. |
| `brand.font` | The name of any Google font. |
| `brand.logo` | Optional: an `https` address of their logo. |
| `brand.transition` | `slash`, `wipe` or `fade`. |
| `beats` | The video, in order: 1 to 120 beats. |

### Kinds of beat

These are the only kinds. Any other word is refused.

| `kind` | Must have | May have |
|---|---|---|
| `headline` | `text` (2 to 8 words) | `sub` (up to 12 words) |
| `list` | `items` (2 to 6, each up to 5 words) | `text` as its title |
| `proof` | `text`: a number, a rating or a very short claim | `sub` |
| `number` | `text` with one number in it (`12,500+`, `$4.2M`, `87%`) | `sub`: what it is |
| `chart` | `values` and `labels`, one label for each value | `text` as its title, `chart`, `unit`, `prefix`, `highlight`, `sub` for the source |
| `timeline` | `steps` (2 to 6) | `text` as its title |
| `photo` | `image` | `text`, `sub` |
| `split` | `images` (two) | `text` |
| `logo` | `image`, or the brand's `logo` | `text` |
| `close` | `text`: the name | `lines` (up to 4: address, handle, website) |

Use `close` once at most, as the last beat.

Every beat may also have `seconds`. **2.5 to 5 is right**; a list, a chart or a timeline may take 5 to 8. The lengths add up to the length of the
video, so 60 seconds needs about 14 to 18 beats, not 6 long ones. A beat that is too short to read is made longer.

Put `*asterisks*` round the one or two words of a `text` that matter most: they take the accent colour.

### Numbers, charts and timelines

These three beats draw and animate themselves from plain data:

<img src="/img/kinetic-scenes/outline-data-beats.png" alt="A percentage filling a ring, a bar chart with its highest bar picked out, a line chart and a timeline, all made from an outline" width="825" />

```json
{ "kind": "number", "text": "87%", "sub": "of visitors leave a slow page" },
{ "kind": "chart", "text": "Cups sold *each day*", "labels": ["Mon", "Tue", "Wed", "Thu", "Fri"], "values": [80, 95, 140, 120, 190], "sub": "Source: our till" },
{ "kind": "chart", "chart": "line", "text": "Orders *doubled* in a year", "prefix": "$", "labels": ["Jan", "Apr", "Aug", "Dec"], "values": [1200, 1380, 1900, 2500] },
{ "kind": "timeline", "text": "How we got here", "steps": [
  { "label": "2019", "text": "First coffee cart" },
  { "label": "2021", "text": "Our own café opens" },
  { "label": "2026", "text": "Three cafés in town" } ] }
```

- **`number`** counts up from zero to the number in `text`, keeping its signs and commas. A percentage from 1% to 100% also
  fills a ring.
- **`chart`** grows bars, or draws a line when `"chart": "line"`. Bars take 2 to 8 values, none below zero, and always
  start at zero. A line takes 2 to 24 values and suits a change over time; when all its values are high, its scale starts
  above zero so the change shows. Write `values` as plain numbers and put the sign in `unit` (`%`, `k`, `hours`) or
  `prefix` (`$`). The highest value is picked out in the accent colour; `highlight` names another label instead. With long
  labels the bars lie on their side by themselves.
- **`timeline`** draws from one step to the next. `label` is a date, a time or "Step 1"; `text` says what happened in up
  to 5 words. It runs across a 16:9 video and down the others.

**The values must be the person's own, or from a source you can name** (put it in `sub`). A chart of made-up numbers is a
false claim: if they gave you none, ask, or use a list.

### Pictures

`image` is an `https` address of a picture that really exists, or the file name of a picture the person has
(`"coffee.jpg"`). For a file name,
the app asks the person for that picture when they paste your answer, so ask which photos they have and use those names. **Never make up a
picture's address.** Without pictures, use headline, list, proof, number, chart and timeline beats: the app adds moving shapes in the brand's
colours behind the words.

## Make it good

- The first beat is the hook: a question, a surprise or a problem. Never a greeting, and not the brand's name.
- One idea per beat. Vary the kinds: never more than two headlines in a row.
- Use only facts the person gave you. Never invent numbers, reviews, prices or addresses. If you need one, ask.

## How to answer

1. Give the whole outline as **one JSON code block**, or as a `.json` file if you can make files, with straight quotes, no comments and nothing left out.
2. Tell the person what to do with it:

   > Open https://kinetic-scenes.unysonplus.com/ and choose **An answer from ChatGPT or Gemini**. Paste my whole answer
   > and press **Open it**, or click **Upload its .json file** if I gave you a file. The video plays, every word can be changed, and **Export** saves it.

3. **If you can run code**, also give a link that opens the video in one click. Encode it with code, never by hand:

   ```python
   import json, urllib.parse
   link = "https://kinetic-scenes.unysonplus.com/#outline=" + urllib.parse.quote(json.dumps(outline, ensure_ascii=False))
   ```

4. If they come back with a list of problems, fix them and send **the whole JSON again**, not only the changed part.

## The whole scene file

A scene file gives control over every layer and every move. It is longer and easier to get wrong, so use it only when an
outline is not enough. Read these first; they are plain text, made from the app's own code:

- [Scene format](https://kinetic-scenes.unysonplus.com/skill/reference/scene-format.md): every field and layer type
- [Presets](https://kinetic-scenes.unysonplus.com/skill/reference/presets.md): the only names a clip may use, with their settings
- [Motion rules](https://kinetic-scenes.unysonplus.com/skill/reference/motion-rules.md): timing and layout
- [Styles](https://kinetic-scenes.unysonplus.com/skill/reference/styles.md) and [sounds](https://kinetic-scenes.unysonplus.com/skill/reference/sounds.md)

A scene file starts with `"format": "unysonplus-scene", "version": 1` and has a `stage` and `layers`. The person opens it
the same way as an outline (the link in step 3 takes outlines only).

## If you are working in the person's browser

An AI that controls the browser can do it all in the page: **File › From ChatGPT or Gemini…**, put the JSON in the box
under **2. Add its answer**, and press **Open it**. In a browser with WebMCP, the open Studio also offers its own tools
(`get_scene`, `set_text`, `add_clip`, `check_scene` and others) for changing the scene afterwards.

## Short version

[kinetic-scenes.unysonplus.com/llms.txt](https://kinetic-scenes.unysonplus.com/llms.txt) has the outline format and these
links in one plain text file.
