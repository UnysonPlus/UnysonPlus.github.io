---
sidebar_position: 2
title: The Studio
description: The parts of the Kinetic Scenes editor, a first scene step by step, saving and opening projects, and every keyboard shortcut.
---

# The Studio

The Studio runs in your browser at [kinetic-scenes.unysonplus.com](https://kinetic-scenes.unysonplus.com/). Nothing to
install; your work is saved in the browser as you go (and as a project file when you choose **Save**). It opens on the
[start screen](./start-screen.md) (*What do you want to make today?*), over a demo: a 38-second promo in six acts, each a
group on the timeline, that uses a wide range of presets. Close the start screen and double-click an act to see how it
is built.

<img src="/img/kinetic-scenes/studio.png" alt="The Studio with its demo scene" width="1920" />

## The parts of the screen

### The top bar and the menus

Beside the logo is a menu bar, like a desktop editor's. Click a menu to open it, move along the bar to the next one, and
use the arrow keys and Enter inside; each entry shows its keyboard shortcut. On a narrow window the menus fold into one
**☰** button.

| Menu | What is in it |
|---|---|
| **File** | **Projects…** and **Project notes…** ([projects](./ai-agents.md#projects)), **Start something new…** (the start screen), **New** (an empty scene with the same screen sizes and fonts; Undo brings the old one back), **New from template…**, **Open…** (a `.scene.json` project file), **New from a screencast…**, **Save** (into the project folder when a project is open, else downloads the project file; Ctrl+S), **Copy scene file**, **Download a copy**, **Load the demo**, **Export…** |
| **Edit** | Undo, Redo, Duplicate, Delete, Rename, Select all, Group, Ungroup |
| **View** | The screen size (Desktop, Laptop, Tablet, Mobile), the height mode, Safe area, Camera view, Full screen |
| **Insert** | Every kind of layer (the same as the timeline's **+** buttons, plus **Free stock…** and **Lottie animation**), **Audio…**, **Music…**, a **Marker**, and **A piece…** |
| **Scene** | Scene settings, Styles and brand kit, Check scene, Check the layout |
| **AI** | AI assist, AI settings (style, voice, look and fix), Voice-over from a script, **Make one like this…**, **Make music…** |
| **Tools** | [Add-ons](./addons.md), **Make music…**, [Videos from a spreadsheet…](./batch-videos.md), [Build with cursors…](./build-with-cursors.md), [Line chart from numbers…](./line-charts.md), [Drop with physics…](./sketch-and-physics.md), [Second listener…](./second-listener.md), [Make a reel from a video…](./make-a-reel.md), Separate voice and music, Transcribe a voice-over (with footage or an audio clip selected) |
| **Help** | **What's new** (the newest features), **The manual**, **Connect your AI agent**, **Your first scene (guide)**, **Keyboard shortcuts**, **What is new** (the roadmap) |

On the right, **Undo**, **Redo** and **Export** (HTML, embed code, share link and video; see [Export](./export.md)) stay
one click away.

### The library (left)

Four tabs:

- **Presets:** every animation, grouped by technique (Text, Reveal and exit, Move and scale, Emphasis, Cursor and
  tours, Scene transitions, Ambient and backgrounds, Code, 3D) or, with the **By goal** switch, by what you want to do
  (make a headline land, reveal a picture, edit a talking head…). Hover a preset to see it play. Drag it onto a timeline row, or select a
  layer and click it to add it at the playhead. Presets that don't fit the selected layer are dimmed. The full list is on
  the [Presets](./presets.md) page.
- **Pieces:** ready-made animated pieces (a comment box, a prompt bar, a chat window, a growth chart, a title card, a voice
  note, a newspaper front page, a banknote…),
  added at the playhead as ordinary groups. See [Video editing effects](./video-effects.md#ready-made-pieces).
- **Sounds:** 29 built-in sounds, made by the player itself. See [Sound](./sound.md#built-in-sounds).
- **Styles:** 51 looks and motion styles (colours, fonts, motion personality and sounds) to apply or start from. See
  [Styles](./stage.md#styles).

<img src="/img/kinetic-scenes/library-presets.png" alt="The Presets tab" width="232" /> <img src="/img/kinetic-scenes/library-pieces.png" alt="The Pieces tab" width="232" /> <img src="/img/kinetic-scenes/library-sounds.png" alt="The Sounds tab" width="232" /> <img src="/img/kinetic-scenes/library-styles.png" alt="The Styles tab" width="232" />

### The stage (middle)

The preview is a real browser window of the chosen size, scaled to fit, so layouts behave exactly as they will on a
visitor's screen. Above it:

- **Screen size:** desktop (1920 × 950), laptop (1440 × 780), tablet (820 × 1080) and mobile (390 × 740). In
  [video mode](./video.md) this becomes the list of video formats, each shown at its exact pixel size.
- **Height mode:** Ratio, Capped or Fill (see [the stage](./stage.md#height-modes)).
- **Safe area** (in video mode, **App guides**): shows the safe zone, or where the app covers the picture.
- **Camera view:** shown when the scene has a camera; turn it off to select and drag layers in the flat layout.
- **Full screen** (F): plays the scene without the editor. A web scene fills your screen at its real size; a video keeps
  the shape of the format on show, as tall or as wide as the screen allows, with black bars around it (a 9:16 reel stays
  9:16 and takes the full height).

On the stage, click a layer to select it, drag it to move it, drag its handles to resize it, Shift-click to select more,
and double-click a group to step inside it. Click empty space (on the stage or the dark area around it) or press Escape to
clear the selection. Layers that cover the whole stage (a background, a glow, a particle field) are skipped by clicks, so
they never get in the way of what is on top of them, and a click where only they are clears the selection: select them
from the timeline.

- **Snapping:** while you drag, the layer's edges and centre snap to the middle of the stage and to the edges of the
  [safe area](./stage.md#the-safe-area), and a guide line shows where it snapped. Hold **Alt** while dragging to place it
  freely.
- **Edit text in place:** double-click a text layer to type straight onto the stage, in its own font and size. **Enter**
  keeps the change (Shift+Enter starts a new line), **Escape** cancels it, and clicking away keeps it.
- **Selecting several:** Shift or Ctrl (⌘ on a Mac) + click adds a layer to the selection or takes it out, dragging on
  empty stage draws a box that selects every layer it touches, and **Ctrl+A** selects every unlocked layer. Drag any of
  them and they move together, snapping as one.
- **Lock:** right-click a layer's row in the timeline and choose **Lock** so it stays put. A locked layer can still be
  selected (its tag on the stage says *locked*), but it can't be dragged, and Ctrl+A and Align leave it out.

#### Align and distribute

With one or more layers selected, the Inspector shows **Align and distribute**:

| Row | Buttons | What it does |
|---|---|---|
| **Align** | Left, horizontal centres, right, top, vertical centres, bottom | Lines up the edges or centres |
| **Distribute** | Top, vertical centres, bottom, left, horizontal centres, right | Spaces the edges or centres evenly |
| **Distribute spacing** | Equal gaps down, equal gaps across | Makes the gaps between layers the same |

**Align to** chooses what they line up against: the **Selection** (each other; shown when two or more are selected),
the **Stage** or the **Safe area**. Distributing among the selection needs three layers or more; against the stage or
the safe area, two are enough. Every change is one step in the undo history.

### The transport and the timeline (bottom)

Play, pause, back to the start and a scrubber, plus the sound switch for the preview. The timeline lists the layers
(top to bottom, as drawn) with their clips as coloured bars, the audio rows with their waveforms, the camera row and the
markers. The **+** buttons add layers: Text, Shape, Image, Footage, 3D, Line, Code, Diagram, Cursor, List, Captions,
Flow, plus Audio, Camera keys and Markers.

<img src="/img/kinetic-scenes/timeline.png" alt="The timeline" width="1348" />

- **Move** a clip by dragging it; **trim** it by dragging its ends. Clips snap to the playhead and to other clips.
- **Groups** (acts) show as one bar; double-click to step inside, where the timeline shows the group's own clock.
- **Right-click** a row for Duplicate, Group, Ungroup and Delete; **double-click** a name (or F2) to rename it.
- **Zoom** with the slider on the right.

#### The clock

The time beside the play button reads as a clock, **minutes:seconds.hundredths**, with the hours in front once a scene
passes an hour: `0:04.50 / 0:30.00` for a reel, `4:47.00 / 12:53.21` for an explainer, `1:02:05.25` an hour in. The
playhead's readout at the top left of the timeline uses the same clock, and the full-screen preview shows tenths
(`4:47.0`). The hundredths stay because timing is set to the frame. (Before Studio 0.1.78 these were plain seconds,
`287.00 / 773.21 s`, which made a long scene hard to follow.) Times you type into the Inspector stay in seconds.

#### Play waits for the footage

Press play while a scene's footage, pictures or sounds are still loading (a scene you have just opened, a long video in
the first seconds, a slow connection) and the scene does not start without them. It looks at what the **next four
seconds** show and say; if any of it has not arrived, the clock waits and a ring over the stage shows how much has
loaded (**Loading 60%**, also shown beside the clock in the transport). Once everything is in, it plays by itself, from
where you pressed play. Before, the clock started at once: the footage stayed blank or frozen on its first frame while
the text and the voice ran on, and reloading the page was the only cure.

- **A quick load never shows the ring**: it appears only after a third of a second, so a scene that is already loaded
  plays at once.
- **Opening a project shows the ring too** (Studio 0.1.91+): its words appear at once but its pictures and footage take
  a moment to arrive from the AI Dev Kit, so the stage is dimmed under a ring with the percentage until every picture
  and video of the scene is in (30 s at most). Press play during it and play waits for the first seconds, then starts.
- **The voice-over is waited for as well**: Play holds until the voice lines and music that start in the next four
  seconds are decoded, so the first line never comes in late, and each line plays once.
- **While playing**, what shows in the next second is checked every half second: a picture or footage that has not
  arrived holds the scene with the ring instead of appearing blank. A file that still has not arrived after 20 seconds
  is skipped from then on, so a broken address cannot hold the scene every time.
- **Sound counts only when it is on**, and only the sounds that start in those four seconds: a visitor who has not
  turned the sound on neither waits for it nor downloads it, and a long music bed that is already running when the sound
  is turned on joins as soon as it arrives instead of holding the picture (player 0.0.84+).
- **Footage that runs out while playing** (a long video on a slow connection) holds the whole scene the same way, with
  the ring, then carries on, so the picture and the voice stay together.
- **Press play (or Space) again while it waits** to stop waiting.
- **It never waits for ever**: after 20 seconds it plays anyway, so one file that will not load cannot stop the scene.
- The same happens **wherever the scene plays**: on your website, in an exported page, in the full-screen preview. A
  video export is not affected (it loads every frame before drawing it).

### The Inspector, Check and Scene file (right)

- **Inspector** edits whatever is selected: the scene (nothing selected), a layer, a clip, an audio clip or a camera key.
- **Check** lists what could be better, with one-click fixes (see [Check scene](./check-scene.md)). The badge counts the
  warnings.
- **Scene file** shows the whole scene as JSON. Edit it directly: a valid edit becomes an ordinary undoable change; while
  the text is invalid, the problems are listed and the scene keeps its last valid version.

| The scene | A layer | A clip |
|---|---|---|
| <img src="/img/kinetic-scenes/inspector-made-for.png" alt="The scene's settings" width="343" /> | <img src="/img/kinetic-scenes/inspector-layer.png" alt="A text layer's settings" width="340" /> | <img src="/img/kinetic-scenes/inspector-clip.png" alt="A clip's settings, with its sound" width="340" /> |

### AI assist

The **✦ AI assist** button at the bottom right of the stage opens a chat with the AI Dev Kit on your computer. See
[AI](./ai.md).

## A first scene, step by step

1. **New** in the top bar (or **Start a blank scene** in the Inspector).
2. **+ Text** on the timeline. Type your headline in the Inspector's **Text** box; set its font, size and colour.
3. With the text selected, click **Rise** in the library. A clip appears at the playhead. Drag its end to make it longer
   or shorter.
4. **+ Shape** for a panel behind it; drag its row below the text so it is drawn behind. Give it **Fade**.
5. Press **Space** to play. Switch the screen size to **Mobile** and adjust the text's size and position there: changes
   on a smaller screen are saved for that layout only.
6. Open **Check**: fix anything it lists (most items have a one-click fix).
7. **Export** → download the HTML, copy the embed code, or render a video.

## Saving and opening

- **As you work**, the scene is saved in this browser automatically (a draft).
- **Save** downloads a `.scene.json` project file; **Open** loads one. Project files carry everything except footage,
  which stays in the browser it was added in (it is too big for a project file).
- **Share link** (Export) puts the whole scene in a link; whoever opens it gets their own copy.
- **Copy scene file** (File) copies the scene as text, for pasting into a bug report or a message. Pictures and sound
  kept in the scene make it long; then attach the saved file instead.
- **From WordPress**, **Open in Kinetic Scenes** on the element opens the scene here and **Save to page** sends it back.

## Keyboard shortcuts

The same list is in the Studio: **Help › Keyboard shortcuts**.

| Keys | Does |
|---|---|
| Space | Play / pause |
| Home | Back to the start |
| , and . | One frame back / forward (Shift: one second) |
| ← → (nothing selected) | Playhead 0.1 s back / forward (Shift: 1 s) |
| ← → ↑ ↓ (layer selected) | Nudge it 0.5% (Shift: 5%) |
| ← → (clip selected) | Move the clip 0.05 s (Shift: 0.5 s) |
| Ctrl+Z, Ctrl+Shift+Z or Ctrl+Y | Undo, redo |
| Ctrl+D | Duplicate |
| Ctrl+G, Ctrl+Shift+G | Group, ungroup |
| Ctrl+A | Select all layers |
| Ctrl+S | Save the project file |
| Delete or Backspace | Delete the selected layer, clip, audio clip or camera key |
| F2 | Rename the selected layer |
| M | Add a marker at the playhead |
| F | Full screen |
| Escape | Leave the group, or clear the selection |
