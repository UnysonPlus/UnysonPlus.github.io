---
sidebar_position: 11.5
title: Export and WordPress
description: Getting a scene out of Kinetic Scenes — a standalone HTML page, embed code, share links, the Kinetic Scene element in WordPress, and video through the AI Dev Kit or the browser itself.
---

# Export and WordPress

**Export** in the top bar opens the export window. It has one tab for each way out, and the ← → arrow keys move
between them:

| Tab | What it gives you |
|---|---|
| **Web page** | One `.html` file to open, host or send (below). |
| **Embed code** | A snippet to paste into any page (below). |
| **Share link** | The whole scene inside a link ([Share links](#share-links)). |
| **Video** | An MP4 or WebM, rendered by the AI Dev Kit ([Video](./video)). |
| **Other editors** | Video scenes only: the project for another video editor. |
| **Web folder** | The scene and its media as a folder to put on a site ([Web export](./web-export)). |

A video scene opens on **Video**; any other scene opens on **Web page**. Switching tabs never stops a video that is
rendering. A warning about footage shows on the Share link and Embed code tabs, the two that can't carry it.

**Moving the window:** drag it by its title bar (the row with "Export" and ×) to see the stage behind it, for example
while a video renders. It can go anywhere on screen, but part of its title bar always stays in view so you can drag it
back, and it opens in the middle again next time.

<img src="/img/kinetic-scenes/export.png" alt="The export window" width="560" />

## A page or an embed

- **Download page:** one `.html` file with the scene and its own copy of the player. Open it in a browser, host it, or
  send it. **Embed fonts** packs the scene's fonts into the file so it works offline. Scenes with a 3D layer, a Lottie
  animation or a painted layer add that runtime (3D is about 790 KB).
- **Embed code:** a snippet to paste into any page. It loads the player from kinetic-scenes.unysonplus.com at a fixed
  version that never changes, so the scene keeps playing exactly as it did. Uploaded images make embeds heavy; image
  addresses keep them small.
- Both include the scene's words as text for search engines and screen readers, and keep links working.
- A scene with custom code clips turns them on in its own downloads and embeds (`data-upw-allow-code`); the window says
  so.

Every export records the player version it was made with, so later changes to a preset never alter a scene that is
already published.

## Share links

**Share link** puts the whole scene inside a link. Whoever opens it gets their own copy in the Studio, to watch or change;
their own work comes back with Undo. Nothing is uploaded and no account is needed. Scenes with uploaded images make long
links (image addresses keep them short); footage can't travel in a link.

## Scene links (open a scene from the web)

A **scene link** opens a scene that is published on the web, instead of carrying it inside the link:

```
https://kinetic-scenes.unysonplus.com/?scene=https://share.unysonplus.com/<name>/scene.json
```

It is how you hand someone a video **they can change themselves**: a café you made a reel for clicks the link, changes
the opening hours or a photo, and exports their own copy. Use it when a share link would be too long (scenes with many
pictures, or footage) or when the scene should stay on your own site.

**What the person sees.** The Studio opens straight on the scene (no start screen) with a note: *"Your copy of
"<title>". Click any words or picture to change them, then File › Export… to save your video. Nothing you change here
affects the original."* The `?scene=` part leaves the address once it is read, so reloading keeps their changes. In
Chrome they can export the video with nothing installed (see [Video](#video)); in other browsers Export asks for the
AI Dev Kit.

**How to publish one.** Put the project's `scene.json` and its `media/` folder in one folder on your site, as they are
in the workspace (media paths like `media/p02.jpg` are read next to the scene file). Then:

- **Only `unysonplus.com` addresses open** (`https://` on `unysonplus.com` or a subdomain such as `share.unysonplus.com`).
  Any other address is refused with a note, so nobody can show their own content under the Studio's name.
- **The folder must allow the Studio to read it** (CORS). On an Apache or LiteSpeed host, add to the folder's `.htaccess`:

  ```apache
  <IfModule mod_headers.c>
    <FilesMatch "\.(json|jpe?g|png|webp|gif|svg|mp3|wav|m4a|mp4|webm)$">
      Header set Access-Control-Allow-Origin "https://kinetic-scenes.unysonplus.com"
      Header merge Vary Origin
    </FilesMatch>
  </IfModule>
  ```
- **Custom code clips are removed** on opening, as with a share link: code is the one part of a scene that could act on
  the computer that opens it.
- The original is never changed: the person works on their own copy, in their own browser.

If the files are gone, the Studio says *"The shared scene could not be opened: it is no longer online."*

## The Kinetic Scene element in WordPress

The Unyson+ page builder has a **Kinetic Scene** element (in the Animation Engine extension) that plays a scene inside a
page. It carries its own copy of the player, so no request leaves the site.

- **Open in Kinetic Scenes** opens the element's scene in the Studio; **Save to page** sends it back. The two windows only
  talk to each other.
- It writes the scene's words into the page's HTML for search engines and screen readers.
  Headings in that text never skip a level: when an act plays before the scene's headline, its heading is written at
  the headline's level instead of one below it, so the page's heading outline stays in order.
- **The opening picture loads early.** When the first scene on a page starts by itself (on load or in view) and shows a
  picture in its first half second, the element tells the browser to fetch that picture straight away, before the player
  has started. On a page whose hero is a scene, that picture is usually the largest thing on the first screen, so this
  shortens the wait for it (Largest Contentful Paint). At most two pictures, and only for the first scene on the page.
- **Its fonts load early too.** For that same first scene, the element also asks the browser for the scene's font
  stylesheet straight away. The player holds the first frame until its fonts are in, and without this the browser only
  learns about them after the player script has run.
- The element offers the same playback choices (on load, in view, as the page scrolls, with its own scroll length).
- **It can wait for the page, or skip phones** (Animation Engine 1.5.82+). See
  [Loading after the page, and phones](#loading-after-the-page-and-phones) below.
- Breakpoints follow the **element's** width, not the screen's: in a half-width column a scene uses whichever layout fits.
- A scene with photos, footage or music should go through **Export › For a web page** first: it sizes and trims the media
  to what the scene uses and points the scene at your site. See [Web export](./web-export).

### Loading after the page, and phones

The player is the heaviest part of a page with a scene, and on a phone it is the slowest. A scene at the top of a page
(a hero) starts at the same moment the page is still loading, so the two compete, and speed tests such as PageSpeed
Insights count every second of it. Three options in the element's **Layout** tab deal with this:

| Option | Choices | What it does |
| --- | --- | --- |
| **The animation loads** | With the page (default) · After the page has finished loading | *After the page has finished loading*: the page appears and can be used first. Once it has loaded and the browser is idle, the scene starts when it comes within about one screen of the visitor's view; a scene further down waits until the visitor scrolls near it. Until then the still picture shows (or nothing, without one). |
| **On phones** | Play the animation (default) · Show the still picture only | *Show the still picture only*: phones never load the player. The still picture takes the scene's place, and its buttons still work (below). Larger screens play the scene as set above. |
| **Still picture** / **Still picture for phones** | Two pictures from the Media Library | The scene's still frame in its widest layout, and the same frame in its phone layout. With only one, it is used everywhere. |

**What counts as a phone.** A screen narrower than the scene's second layout. A scene with a Desktop layout from 900 px
and a Mobile layout below it treats anything under 900 px as a phone, so the phone picture and the phone layout always
switch at the same width. A scene with one layout uses 767 px. (Developers can change it with the
`fw_studio_scene_phone_width` filter.)

**The still picture keeps the scene's links.** A picture of a button is still a button. The element works out where each
linked layer of the scene sits at its still frame (its Poster time), in each layout, and lays a clickable area over the
picture there. So "Download" and "See the builder" on a phone still go where they go in the animation. A link made only
of words, with no shape behind it, gets no area of its own. It is still in the scene's text written into the page, like
every link.

**Making the pictures.** Take them at a moment when everything has finished arriving:

- **With the AI Dev Kit** (easiest): ask your agent for the scene's stills at that time (`scene_stills`, or
  `studio-cli stills`), once in the Desktop layout and once in the Mobile one.
- **In the Studio:** set the scene's Poster time to that moment, then tick **Cover image** in Export › Video: it saves
  that frame as a picture.

The clickable areas follow the scene's Poster time. If the Poster time falls while something is still sliding in, take
the pictures a moment later: the areas use where each layer ends up, which matches the later picture.

- **Pinned layers are left out.** A layer pinned to the whole stage (a "Made with" badge in a corner, say) sits outside
  the scene's own frame on a phone, so it gets no clickable area and should not be in the picture either. Hide it
  before taking the stills.
- **A see-through stage needs a see-through picture.** When the scene has no background of its own and the section's
  colour or photo shows through it, take the stills with a transparent background (PNG or WebP), or the picture
  shows as a dark box on the section. The kit's stills come out on black, so for such a scene take the frame from the
  page itself with the page's background hidden (a browser screenshot with no background), or cut the black out.

**What you see.** With *After the page has finished loading*, the picture is there at once and the animation takes over
a moment later. With *On phones: still picture*, a phone shows the picture and never downloads the player. The page
still has the scene's words for search engines either way.

**Set it on every scene of the page.** With the hero alone on *After the page has finished loading*, a scene further
down that loads *With the page* still fetches the player at once on a phone. Give the other scenes the same setting
and the player is not fetched at all until a visitor scrolls near one of them.

**Measured.** Lighthouse with its phone settings:

| | Speed score | Time the page was blocked | Largest picture shown |
| --- | --- | --- | --- |
| A test page, the animation plays on phones (default) | 37 | 610 ms | 14.8 s |
| The same page, still picture on phones | 53 | 10 ms | 10.1 s |
| unysonplus.com home (seven scenes), all loading with the page | 32 | 12.4 s | n/a |
| The same page, hero on still picture for phones, every scene *After the page* | 70 | 300 ms | 5.2 s |

On a computer the same home page went from 81 to 85: there the hero still plays, so the gain is the other scenes
waiting their turn. The test page's slow times come from its own theme; the difference is what the option saves.

**Not in the builder.** While you edit a page, the scene always plays, so you can see what you are changing.

## Video

**Export → Video** renders an MP4, WebM or ProRes file, frame by frame, so every frame is exact (3D and footage included),
however slow the machine.

- **A web scene:** pick a size (Full HD, HD, 4K, vertical 1080 × 1920 or square); the size picks the layout, as a screen
  that size would.
- **A video scene:** its formats, one or all of them in one go.
- Frame rate 24, 25, 30, 50 or 60; **see-through background** for video scenes (WebM or ProRes 4444; the kit's `render --transparent` works for any scene), **reference footage** in the full
  composite, and a **cover image**. See [Video mode](./video.md#exporting-a-video).

**With the AI Dev Kit** (the default): the kit on your computer renders it in a headless browser and encodes it with
ffmpeg, mixed to -14 LUFS. If [FFmpeg](/kinetic-scenes/ffmpeg) is missing, the Export panel says so and the kit can install it with one click.

**Nothing renders blank.** Before the first frame, the kit waits for the scene's fonts, for every picture to load and
decode (pictures used as backgrounds too) and for every 3D model to appear. If something still fails to load or runs
out of time, the render goes ahead without it and says so: the Export panel lists what was missing, and
`studio-cli render` prints *Rendered without: …*. Fix the address or the file and render again, instead of finding a
blank frame in the finished video.

**Rendering fast, on your graphics card.** The kit renders as fast as the computer allows, with nothing to set:

- **Drawing:** the headless browser draws on the strongest graphics card the computer has. If only the software
  renderer is available, it uses that (slower, same result).
- **Encoding:** the kit tries the card's own H.264 encoder once with a tiny test clip (NVIDIA NVENC, AMD AMF, Intel
  Quick Sync or Apple VideoToolbox) and uses the first that works; otherwise the processor encodes (libx264). The file
  is the same either way, only faster.
- **Several frames at once:** frames are taken in several browser tabs at the same time (a quarter of the processor's
  threads, between 2 and 6) and handed to the encoder in order.
- **Footage made easy to seek:** before rendering, each video layer gets a copy with a key frame on every frame, cached
  so the next render skips it. Sound still comes from the original. On a 10-second clip of a 3200 × 1800 screen
  recording this took the frames from 35 s to about 7.5 s. The screen recording playing on a **3D phone, tablet, laptop
  or monitor** gets the same copy (AI Dev Kit 1.13.40+): 16 seconds of a phone and a laptop each playing a recording
  went from 77 s to 46 s.
- **3D layers cost the most:** each frame draws the 3D object on the graphics card in every tab, so a scene with 3D
  devices takes about three times its own length to render on a mid-range card, against well under that for words,
  pictures and footage.

**Rendering again renders only what changed** (AI Dev Kit 1.13.58+). The kit cuts each video into pieces of 3 seconds
and keeps the last render of each scene. When you render the same scene again, at the same size and in the same format,
only the pieces whose pictures changed are rendered; the rest are taken from the last render as they were, and the pieces
are joined without encoding them again. The sound is mixed afresh every time, so a change to the music or a volume costs
almost nothing. When it is done, the Export panel says how many pieces were reused.

- **What counts as a change to a piece:** any change to a top-level layer that can be on screen during it (from its in
  point to its out point, or the end of the scene if it has none), a layer it follows or points at, or a picture or
  video it shows (a file replaced under the same name counts too). With captions, a mascot or word pins, a new
  voice-over take counts as well, because they follow its words.
- **What re-renders everything:** the stage (its background, fonts or layouts), the camera, the size, the frame rate,
  motion blur, the graphics card's encoder, or a new version of the player.
- **How much it saves:** a group counts as one layer, so a scene made of acts (a group for each, with its own in and
  out points) saves the most. Across 251 of our own scenes, changing one top-level layer left about a fifth of the video
  to render again (the median), and a quarter of the scenes needed 14% or less. In a test on a 20-second scene, the
  second render with nothing changed took 4 s instead of 24 s, and with one act's text changed, 15 s. The video matched a
  full render of the changed scene on every frame.
- **Rendering it all again:** `studio-cli render scene.json --fresh`, or `fresh: true` on the `scene_render` tool,
  renders every frame in one pass and leaves the saved pieces alone.

The kit keeps the pieces of up to 12 scenes for 14 days, in `capture-out/studio-render-cache` beside where it runs. A
scene is known by its title, so two scenes with the same title share one slot: rendering one after the other works, but
reuses less.

For a computer where the graphics card misbehaves, `STUDIO_RENDER_GPU=0` turns the card off for drawing and encoding,
`STUDIO_RENDER_WORKERS=<n>` sets the number of tabs, and `STUDIO_RENDER_PROXY=0` skips the footage copies (environment
variables for the kit, set before starting it).

**Without the kit:** where the browser can draw part of a page into a picture (HTML-in-Canvas, on by default in Chrome
157 and later), Export offers **Render in this browser**: the same exact,
frame-by-frame MP4 with its sound, rendered and encoded by the browser itself (H.264 and AAC), with nothing installed.
See-through and ProRes exports still need the kit. A scene can run up to an hour, but a long video is usually still
better rendered as chapters and joined (see [Long videos](./long-videos.md)). When the scene has a voice-over, the video section also offers the
[second listener](./second-listener.md), notes on how it sounds before you render.

**Motion blur** (a checkbox, with the AI Dev Kit): a real camera's shutter stays open for part of each frame, so
something moving fast smears along its path. A render without it shows a crisp copy in each frame, which reads as
stepping on fast moves (whip pans, slams, a logo flying in). With motion blur on, the kit captures 8 moments spread
over half of each frame's time (a 180-degree shutter, as film cameras use) and blends them into the frame.

<img src="/img/kinetic-scenes/motion-blur.png" alt="A box moving fast: without motion blur (top) crisp, with motion blur (bottom) smeared along its direction" width="320" />

It changes nothing that stands still, and costs time: each frame is captured 8 times, so the render takes about twice
as long or more (a 1-second test took 6 s without, 15 s with). Agents: `studio-cli render scene.json --blur` (or
`--blur 2` to `16` for the number of moments, 8 by default), or `blur` on the `scene_render` tool. Not available for a browser
export.

### For another editor

**Export › For another editor** (video scenes, in a project, with the AI Dev Kit) writes the scene's cut as a project
other video editors open, into the project's `renders/edit` folder:

| File | Opens in |
|---|---|
| `project.fcpxml` | DaVinci Resolve (File › Import › Timeline), Final Cut Pro (File › Import › XML) |
| `project.xml` | Premiere Pro (File › Import) |
| `captions.srt` | the voice-over's words as subtitles: any editor, CapCut, YouTube |
| `README.txt` | these steps, and what was left out |

Each footage layer and sound clip is on its own track (the bottom layer lowest), at its place in time with its in and
out points and volume. The **graphics** (titles, shapes, 3D, captions as designed) come in as one see-through clip on
the top track: render the scene first with **See-through** as a **MOV** (ProRes 4444) into the project, then write the
editor project again. Use it to grade the footage, add effects only those editors have, or hand the edit to someone
who works in one of them.

Limits: media is referred to where it is in the project folder (move the folder and the editor asks you to find it).
Effects, transitions and keyframes made in Kinetic Scenes are not recreated as editor effects: they are part of the
graphics clip, or baked into footage only in the finished video. Subtitles need transcribed words (select the
voice-over, Words). Checked as valid files with the right clip timings; tell us if an editor reads one wrongly.
Agents: `studio-cli edit-export scene.json`, MCP `scene_interchange`.

**How the two compare** (measured 2026-10-28 on the Studio's 38-second demo scene, 1920 × 1080 at 30 fps, on a PC with
a GeForce GTX 1660 Ti):

| | AI Dev Kit | In this browser |
|---|---|---|
| Time | 46 s (the graphics card draws, NVENC encodes, 4 tabs at once) | 31 s |
| The picture | the reference | the same frames: 2D layers identical, 3D layers within a hair (0.99 similarity overall) |
| File size | 21 MB | 45 MB (a higher bitrate) |
| Needs | the kit and ffmpeg | Chrome 157 or later (HTML-in-Canvas is on by default) |

Both seek every frame exactly rather than recording the scene as it plays, so neither drops or repeats a frame. The kit
stays the default: it works in any browser, makes smaller files and does see-through and ProRes; without it, Chrome's
own export is the quick choice for a plain MP4. Pictures and footage from other sites (stock photos, a scene link's
media) are fetched first and drawn from a copy, because the browser leaves another site's picture out of a drawn page;
one whose site does not allow it comes out blank. (Before Studio 0.0.97, 3D layers came out in the wrong place in a
browser export. Before Studio 0.1.39, Chrome's shipped version of HTML-in-Canvas, which marks the canvas
`content="drawable"` rather than `layoutsubtree`, was not recognised, and pictures from other sites came out blank.)
