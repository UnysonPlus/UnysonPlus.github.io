---
sidebar_position: 2.49
title: Logo reveal and logo animation
description: Make your logo animate itself in Kinetic Scenes. Upload it in Make a logo animation and pick a sting or a reveal. An SVG logo draws its outline stroke by stroke and fills in, or its letters rise one by one; any logo can wipe in, open from a circle or pop in. Save it as a Lottie file for a website preloader, or as a transparent video.
keywords: [logo animation, logo animation maker, free logo animation, make a logo animation online, logo reveal, logo sting, logo intro animation, 3d logo animation, light trace logo, particle logo animation, shatter logo animation, glitch logo animation, ink logo reveal, animated logo, logo intro, svg logo animation, draw logo outline animation, lottie logo, logo preloader animation, logo end card, kinetic scenes]
---

# Logo reveal and logo animation

**Logo reveal** is a clip that animates the logo itself, not just moves it around as one flat picture. An SVG logo can
draw its own outline, stroke by stroke from left to right, and then fill in. Or each of its letters can rise into place
one by one. Any logo, a PNG or JPG too, can wipe in, open from a circle, or pop in and settle. Set the direction to
**Out** and the same reveal plays backwards as an exit.

<img src="/img/kinetic-scenes/logo-reveal.jpg" alt="Six frames of the Unyson+ logo on a green wall: the outline drawing itself, the letters rising one by one, a wipe, a circle opening, a pop, and the finished logo" width="726" />

It is made for intros, end cards and website preloaders. The same reveal can be saved as a **Lottie file**, so your
logo animates the same way in your videos and on your site.

## Add a logo reveal

1. Add your logo as an image (**Insert › Image**). An **SVG** gives you every style. A PNG or JPG gives you Wipe,
   Circle and Pop.
2. Select the logo, then choose **Add clip › Reveal and exit › Logo reveal**.
3. Pick a **Style** in the Inspector and play it.

You can also add a ready-made ending from your brand kit. Open **Scene › Styles and brand kit**, open your style, and
click **Logo end card**. This adds 3 seconds to the end of the scene: your background, with your logo in the middle
revealing itself (Draw for an SVG, Wipe for a bitmap). Select the logo to change its reveal.

## Make one in the Studio

The quickest way: **Tools › Make a logo animation**, or **A logo animation** in the "What do you want to make today?" box.
It needs nothing installed and no AI agent.

<img src="/img/kinetic-scenes/logo-animation-window.jpg" alt="The Make a logo animation window: a preview of the logo assembling from grains on a dark background, the upload button, the accent colour, background and shape options, the Make it button, and tiles for the six stings and the six reveals" width="860" />

1. Click **Upload your logo** and choose the file. An **SVG** gets every sting and reveal. A PNG or JPG gets the
   Wipe, Circle and Pop reveals (the others are greyed out, and say why when you point at them). Until you upload, the
   preview shows a sample logo.
2. Pick a **sting** or a **reveal** from the tiles. The preview plays it with your own logo, over and over, without
   sound.
3. Choose the options:
   - **Accent colour**: the colour of the light, the flare, the glow, the grains and the ink. Use your brand colour.
   - **Metal colour**: for the 3D turn only, the colour of the brushed metal.
   - **Background**: dark with a pool of light (the default), a colour of your choice, or **see-through**, for a video to
     lay over footage or put on a website. The preview shows a see-through background as a grey checkerboard.
   - **Shape**: wide 16:9, vertical 9:16 (Reels, Shorts, TikTok) or square 1:1.
   - **Add its sounds**: for a sting, its hit, whoosh, shimmer and sparkle, placed on their moments. Turn it off for a
     silent version.
4. Click **Make it**. You get a new scene, about 4 to 6 seconds long, that plays once by itself. The scene you had
   before comes back with Undo.

Every part of it is an ordinary layer with ordinary clips, so change what you like on the timeline: retime the flash,
recolour the light, remove the dust. Then **Export › Video** makes the video (with a see-through background, a WebM).
For a reveal on an SVG logo, **Export › Logo animation** also saves it as a Lottie file.

What the window makes is exactly what an AI agent makes with the kit's `logo_animation` tool, so a sting looks the same
whichever way you make it.

## The styles

| Style | What it does | Logo |
|---|---|---|
| **Draw the outline, then fill** | Each piece of the logo is drawn as an outline, from left to right, and then the fill fades in as the outline fades out. A logo that already has outlines keeps them. | SVG |
| **Light traces the outline, then a flash** (Trace) | Glowing light races round the outline of each piece, from left to right, leaving a faint line behind. As the last pieces finish, the logo flashes white, fills in under the flash, and cools to its own colours. | SVG |
| **Letters rise one by one** | Each piece rises a little way and fades in, one after another from left to right. On a text layer, each letter rises. | SVG or text |
| **Wipe** | The logo is uncovered behind a soft edge that sweeps across it. | Any |
| **Circle opening** | The logo is uncovered by a circle that grows from the middle. | Any |
| **Pop and settle** | The logo pops in, slightly too big, and settles at its size. | Any |

If a PNG or JPG logo is given Draw, Trace or Letters, it wipes in or pops in instead. Check scene tells you so, and offers to
switch the style for you.

### How the logo is split into pieces

Draw, Trace and Letters work on the separate pieces of an SVG logo. Many logos, especially ones traced from a picture, are a
single shape that holds every letter. Logo reveal splits a shape like that into its letters by itself, and keeps the
holes of a letter (the inside of an "o", say) with that letter. The pieces are drawn and raised from left to right, so
the logo is written the way it is read.

## Options

| Option | What it does | Default |
|---|---|---|
| **Direction** | **In** reveals the logo. **Out** plays the same reveal backwards, as an exit. | In |
| **Style** | One of the six styles above. | Draw |
| **Part spent drawing** | Draw and Trace. How much of the clip is spent drawing (or tracing) the outline. The rest fills it in. | 0.7 |
| **Spread between pieces** | 0 draws or raises every piece at once. 1 does them one after another. | 0.55 |
| **Outline colour** | Draw and Trace. The colour of the outline as it draws, or of the light as it traces. Leave it empty to use the logo's own colour. | The logo's colour |
| **Outline width** | Draw and Trace. As a % of the logo's width. Small letters, such as a tagline, get a thinner outline by themselves, so they stay outlines. | 0.45 % |
| **Rise** | Letters only. How far each piece rises, as a % of the logo's height. | 35 % |
| **From** | Wipe only. The side the wipe starts from. | Left |

The clip's **length** and **ease** set the speed and the feel, as with any clip. The default is 2.2 seconds with an
ease-out.

## Save it for a website

Open **Export › Logo animation**. This tab appears when the scene has a logo with a Logo reveal clip.

- **Download Lottie file** saves the reveal as a Lottie animation (`.json`), with the same pieces and timing. A
  website's preloader can play it, and so can any Lottie player (the Animation Engine's Lottie support, a Lottie
  block, or lottie-web). It needs the logo as an SVG. Set how long the finished logo stays on at the end, and the size
  of the file's longer side. A typical logo comes out at 30 to 60 KB.
- For a **video** of it with a see-through background, use **Export › Video** with **See-through background** on. You
  get a WebM with transparency, which works for any logo, a PNG too. For an MP4, give the scene a background colour
  instead.

A gradient fill comes out in the Lottie file as its first colour. In the Lottie file, Trace is a short run of the outline chasing round it, without the glow: Lottie players do not all draw a glow the same way.

## Logo stings

A logo reveal is one clip. A **logo sting** is a whole short composition built round your logo, the kind of logo intro
a motion designer makes: light, particles, a camera move and sound, all timed to one moment. Make one in the Studio with **Tools › Make a logo animation** (see [Make one in the Studio](#make-one-in-the-studio)), or
ask your AI agent for one (see the next section). Either way you can change any part of it afterwards.

<img src="/img/kinetic-scenes/logo-stings.jpg" alt="Top row, the Light trace sting: light tracing the Unyson+ logo's outlines, the flash with a flare across the screen, and the glowing finished logo. Bottom row, the 3D turn sting: the logo in metal turning in from the dark, landing with a flare, and the finished logo" width="726" />

<img src="/img/kinetic-scenes/logo-stings-2.jpg" alt="Four rows of three frames. Particle assemble: grains blowing together into the Unyson+ logo. Shatter and rebuild: shards flying in, the logo slamming together, a ring of light going out. Glitch: the logo cutting in with split colours and jumping slices, then settling. Ink and liquid: a drop splattering into a pool of green ink, the logo brushed on, the finished logo" width="726" />

| Sting | What happens | Length |
|---|---|---|
| **Light trace** (`trace`) | Light traces every outline of the logo in the dark, with dust drifting in the light. On the flash, a pool of light blooms behind the logo and a thin flare crosses the screen. Then a glint passes over the finished logo while the camera keeps moving in slowly. Sounds: a shimmer, a rising swell, a deep hit on the flash and a sparkle on the glint. | About 6 seconds |
| **3D turn** (`3d-turn`) | The logo, made solid in brushed metal, swings in out of the dark as the camera moves towards it. It lands on a low hit with a flare and a soft shadow underneath, turns into the flat logo, and catches a glint. Sounds: a whoosh, a swell, a sub hit and a sparkle. | About 5 seconds |
| **Particle assemble** (`particles`) | A cloud of grains in the accent colour swirls in the dark, then the wind carries them together into the logo. A flare and a bloom of light on the moment it is whole, then the glint. Sounds: a swell, a shimmer, a rising swell, a hit and a sparkle. | About 6 seconds |
| **Shatter and rebuild** (`shatter`) | Shards fly in out of the dark and slam together into the logo. On the impact the logo shakes, a ring of light goes out from it and a flare crosses the screen. Sounds: a riser, a whoosh, a hit with a sub hit under it, and a sparkle. | About 4.5 seconds |
| **Glitch** (`glitch`) | The logo cuts in on a broken signal: slices jump, the colours split into red and blue, scanlines roll over it. It hiccups once more, then locks, the signal clears and a glint crosses it. Sounds: two glitches, a beep, a hit and a sparkle. | About 5 seconds |
| **Ink and liquid** (`ink`) | A drop of ink lands, throws out splatter and spreads into a slowly moving pool of the accent colour, and the logo is brushed on over it in three strokes. Sounds: a drop, three brush swishes, a reveal and a sparkle. | About 5.5 seconds |

All six use a dark background with a soft pool of light in the middle, or no background when you ask for a see-through
one. Choose the **accent** colour, the colour of the light, the flare and the glow; use your brand colour. The 3D turn
also takes the **colour of the metal**. Each part is an ordinary layer with ordinary clips (the logo, the light pool, the
flare, the dust, the grains, the shockwave ring, the ink pool and drops, the 3D logo, all inside a Camera group), so you can retime, recolour or remove any of them.

Stings need the logo as an SVG: they trace its outlines, break it into shards or grains, or make it solid. Their Lottie file holds only the
plain reveal, because Lottie has no glow, particles or 3D. For a website, export the whole sting as a video with a
see-through background.

## Ask your AI to make one

With the [AI Dev Kit](./ai-agents.md), you can ask your AI agent for a logo animation, for example:

> Make a logo animation from my logo at C:\Brand\logo.svg: draw the outline, then fill, on a dark background. I also
> need it as a Lottie file for my website's preloader.

The agent uses the kit's `logo_animation` tool. In one step it makes a Kinetic Scenes project with the reveal, which you
can preview and change in the Studio, and writes the Lottie file next to it. It only renders the video when you ask
for it. From a terminal, the same thing is:

```
node studio-cli.mjs logo logo.svg --style draw --seconds 2.2 --background "#0d181a"
```

For a sting, ask for it by name ("make a light trace logo sting from my logo, in my brand green #2AD38B" or "a 3D
turn sting", "a glitch logo intro", "an ink logo reveal"). From a terminal:

```
node studio-cli.mjs logo logo.svg --sting trace --accent "#2AD38B"
node studio-cli.mjs logo logo.svg --sting 3d-turn --accent "#2AD38B" --color "#e9f3f0"
node studio-cli.mjs logo logo.svg --sting particles --accent "#2AD38B"   # or shatter, glitch, ink
```

`--no-sound` leaves out the sounds. Add `--background transparent` for a see-through video scene, `--aspect 9:16` for a vertical one, and
`--direction out` for an exit. An agent working on a scene it already has adds the clip itself:
`{ "preset": "logo-reveal", "params": { "style": "letters" } }` on the logo's layer.

## Good to know

- **Draw, Trace, Letters and the stings need the SVG's shapes.** When the logo is a picture (PNG, JPG), use its SVG if you have one;
  otherwise Wipe, Circle and Pop look just as clean.
- **Keep the logo set to Contain.** A logo set to fill its box (Cover) is cropped, and Check scene suggests Contain.
- **A text logo** (a wordmark typed in a text layer) can use Letters, Wipe, Circle and Pop. Draw on a text layer rises
  by letter instead.
- **Every frame is the same each time.** A reveal is worked out from the playhead's position, so scrubbing, the preview
  and the exported video all show the same picture.
