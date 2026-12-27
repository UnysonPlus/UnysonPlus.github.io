---
sidebar_position: 4
title: Presets
description: Every Kinetic Scenes preset — what it does, which layers it works on and its settings — generated from the Studio's own catalogue.
---

# Presets

A preset is one animation placed on a layer as a **clip**: it starts at a moment, lasts a length, has an easing and its
own settings. Drag one from the library onto a timeline row, or select a layer and click it to add it at the playhead.
Hover a preset in the library to see it play.

<img src="/img/kinetic-scenes/library-presets.png" alt="The Presets tab of the library" width="232" />

**Direction.** Presets that bring something in can also take it out: set **Direction** to **Out**. An exit is not the
entrance played backwards: exits default to the **Leave** ease, which speeds up out of frame.

**Easing.** Each preset has a default ease measured from professional motion design; the Easing menu lists twelve
**measured eases** first, with what each is for (see [Timeline and animation](./timeline.md#eases-and-curves)).

**Sound.** Any clip can carry a sound that moves with it (see [Sound](./sound.md#sounds-on-clips)).

**Staggered text presets** (Rise, Stretch, Blur in, Flip…) animate letter by letter or word by word, with a **Stagger**
and a **Rhythm**: natural (uneven, but the same on every play), even, or **spoken**.

**Spoken rhythm (narration captions).** Animated word by word with the Spoken rhythm, a text layer brings each word in
as the voice-over says it, using the voice clip's transcribed words: write the sentence the voice reads, put the clip
where the sentence starts, and give it the sentence's length. The words are matched in order, so a word the voice skips
or says differently just keeps the pace of its neighbours; if fewer than half match, the preset falls back to an even
stagger. It needs a voice clip with its words (record or generate the voice-over, then transcribe it) and a layer that
is not inside a group. Combined with marked words this gives the reel caption look: a sentence across the top, each word
sharpening as it is said, the key words in an accent colour.

This page is generated from the Studio's own preset catalogue, so it lists every preset with its exact settings.

## Text

| Preset | What it does | Works on | Settings |
|---|---|---|---|
| **Rise** | Letters or words rise into place one after another, from behind an invisible mask. | text | Direction, Animate by, Stagger, Rhythm, Distance, Mask |
| **Slam** | Lands from a large, blurred scale, as if thrown at the screen. | any layer | Direction, Start scale, Blur |
| **Stretch** | Letters grow out of a line, squashed, then spring to full size. | text | Direction, Axis, Stagger, Rhythm, Squash |
| **Scramble** | Letters flicker through random characters and settle on the real text, left to right. | text | Characters, Flicker rate |
| **Typewriter** | Letters appear one at a time, as if being typed. Caret adds a typing cursor that blinks once the line is done (a prompt box, a search field). | text | Direction, Caret |
| **Blur in** | Letters or words sharpen out of a soft blur, one after another. | text | Direction, Animate by, Stagger, Rhythm, Blur |
| **Flip** | Letters or words flip up into place in 3D, like a departure board. | text | Direction, Animate by, Stagger, Rhythm |
| **Tracking** | Letter spacing opens out (or closes in) as the text fades in. | text | Direction, Start spacing |
| **Count up** | The number in the text counts up to its value, keeping any prefix, separators and suffix ("$12,500+"). A clock ("0:45") counts in minutes and seconds. | text | Count from |
| **Change text** | Swaps the words for new ones on cue ("booting" to "ready in 45 s", "1 / 10" to "2 / 10"): the old text leaves as the new one arrives. Chain several on one layer to step through a sequence; each starts from the text the one before it left. | text | New text, Style |
| **Carry in** | The first word slides in big and fast and each following word travels less, so the line arrives with momentum instead of an even stagger. | text | From, First word travels, Each next word, Stagger |
| **Gravity drop** | Letters (or words) fall from above one after another, bounce and settle, each with a little tilt that straightens as it lands. Out, they drop away under gravity. Big, bold words suit it: a hook, the name of a thing. | text | Direction, Animate by, Drop from, Bounce, Stagger |
| **Knockout** | The words are cut out of a solid block that wipes on, so the footage (or whatever is behind) shows through the letters. Knockout captions: big, heavy words over a talking head. | text | Direction, Block colour (light), Padding |
| **Odometer** | The number in the text rolls into place like a car's odometer: every digit turns, and each only moves on when the one to its right passes 9. Write the final number in the text. | text | Roll from |
| **Running timecode** | A timecode in the text (00:00:00:00, hours to frames) runs while the clip plays, like a camera or an editor. Write a timecode in the text; the clip sets how long it runs. | text | Start at, Frames a second |
| **LED sign** | A dot-matrix LED sign types the line out letter by letter, each lit dot glowing, while the room dims (everything under this layer darkens; a cut-out person above it stays lit, so the sign glows behind them). A heavy font reads best. | text | Direction, LED colour, Dot size, Dim the room |
| **Flip clock** | A split-flap card counts from one number to another (3, 2, 1), each step flipping down like an airport board, in the layer’s own font and colour on a dark card. Pairs with a tick for each flip. | text | From, To, Card |
| **Crayon** | The word is written in crayon, letter after letter as if drawn left to right, in a waxy, grainy line, then an underline is scribbled under it. Takes the layer’s font and colour; a heavy, rounded font looks most like crayon. Behind the speaker’s head, put it under the cut-out person. | text | Direction, Then underline it |
| **Outline** | The fill drains out of the letters, leaving their outline (in the text colour, or one you choose). | text | Direction, Line, Colour |
| **3D offset** | Solid layers stack up under the letters, growing out diagonally as if the type were extruded. | text | Direction, Depth, Step, Shadow colour |
| **Gradient letters** | A gradient fills the letters and travels slowly through them while the clip plays. | text | From, To, Angle |
| **Skew** | The letters lean into the motion (or straighten up again, out). | text | Direction, Lean |

## Reveal and exit

| Preset | What it does | Works on | Settings |
|---|---|---|---|
| **Fade** | Fades in or out with a small drift, optionally scaling or blurring as it goes. | any layer | Direction, Drift X, Drift Y, Scale, Blur |
| **Logo reveal** | The logo animates itself. Draw: an SVG logo's outline is drawn stroke by stroke, left to right, then filled. Trace: glowing light runs round each outline and the logo flashes white as it fills. Letters: each letter rises into place (an SVG's pieces, or a text logo's letters). Wipe, Circle and Pop work for any logo, a bitmap too (a bitmap given Draw or Letters gets a wipe or a pop). One traced path holding every letter is split into its letters by itself. Out plays it backwards as an exit. Export › Logo animation saves it as a Lottie file for a website preloader. | image, text | Direction, Style, Part spent drawing (Draw, Trace), Spread between pieces, Outline colour (Draw, Trace; empty = the logo's colour), Outline width (Draw), Rise (Letters), From (Wipe) |
| **Wipe** | Reveals or hides behind a straight edge sweeping across. | any layer | Direction, From |
| **Iris** | Opens (or closes) through a growing circle. | any layer | Direction, Centre X, Centre Y |
| **Slide** | Slides in from a side (or out to one) while fading. Motion blur smears it along the move while it is fast, so a quick move reads as speed. | any layer | Direction, From, Distance, Motion blur |
| **Grow** | Draws out from one edge or the centre. Made for lines and bars. | any layer | Direction, Axis, From |
| **Stack** | Drops in from just above and settles, like a card landing on a pile. Stagger several to build a stacking list. | any layer | Direction, Drop from |
| **Draw** | A line (or flow lines) draws itself from its start to its end; out erases it. Arrowheads ride the tip. | line, flow lines | Direction |
| **Fly-in strip** | Flies in from a side and lands at a slant with a little overshoot, like a headline strip slapped on the screen. Give several tilted headline pills this, a moment apart and from alternating sides, for a headline storm. | any layer | Direction, From, Slant |
| **Receipt printer** | Prints out of a slot at the top of its box in short jerky feeds, like a receipt or a ticket: good for a slip, a card or a list arriving. | any layer | Direction, Feeds |
| **Dot reveal** | The picture builds itself out of glowing dots that light up and swell until they touch, then snaps into focus. Out runs it backwards. Works on footage, pictures, text and shapes. | any layer | Direction, Dot spacing, Glow |
| **Soft wipe** | A wipe with a feathered edge: the layer fades in (or out) along a moving soft line. | any layer | Direction, From, Feather |
| **Blinds** | Revealed (or hidden) in strips, one after another, like a stair wipe. | any layer | Direction, From, Strips, Stagger |
| **Pixelate** | Pixel art: the layer resolves out of big square pixels (or breaks up into them, out). | any layer | Direction, Biggest pixel |
| **Brush strokes** | Watercolour and ink: the layer paints on in a few brush strokes, row after row, each with a ragged end. | any layer | Direction, Strokes, From |
| **Blow away** | The picture crumbles into grains the wind carries off, sweeping across it (In: they blow back together). On a person cut out of the footage, over a shot of the empty room, the person is blown away and the room stays. | footage, image | Direction, Wind, Grain size |

## Move and scale

| Preset | What it does | Works on | Settings |
|---|---|---|---|
| **Pop** | Scales up into place with a little overshoot (or down and away). | any layer | Direction, Start scale |
| **Zoom** | Eases in from smaller (or larger) with a fade, no overshoot. A start scale above 1 lands it from close up. | any layer | Direction, Start scale |
| **Spin** | Turns into place while scaling up. | any layer | Direction, Turns |
| **Keyframes** | Hand-set values at moments within the clip: position, scale, rotation, opacity and blur. | any layer | – |
| **Progress bar** | A bar fills the shape from one value to another over the clip: the shape is the track. Use the None ease for a steady load. | shape | From, To, Bar colour, Fills |
| **Morph into** | Glides into another layer: to its place and size (and, between two shapes, its colour and corners), then hands over to it in a short crossfade, so the same word, card or screenshot carries on into the next act instead of fading out and in again. The other layer stays hidden until the handover. | text, shape, image, footage, 3D, group, diagram, code | Into layer, Handover |
| **Follow path** | Travels along a line layer (or one of the lines of a flow layer), from one point of it to another. Turn to follow makes it face along the line; Trail leaves a fading streak behind it (a comet). | text, shape, image, footage, 3D, group, diagram, code, list | Line or flow layer, Which flow line, From, To, Turn to follow, Trail length, Trail colour, Trail width |
| **Split push** | For a talking head: this card, screenshot or clip slides down from the top and pushes the speaker into the lower half of the frame (their face stays in view, nothing is squashed); the out clip slides it back up and gives the frame back. Put this layer over the top half; the speaker is the footage layer you pick, or the biggest one. | any layer | Direction, Pushes, Frame it takes |
| **Cut through** | Shows the layers inside the group one at a time, a hard cut every few tenths of a second: news pages, pictures or headlines cutting in on each spoken word. For a match cut, keep one word locked on top in a layer of its own (the Match cut piece). | group | Cut every, Start again after the last |
| **Shrink into** | Shrinks the speaker into a tile or a corner, with rounded corners and a soft shadow: the centre of a profile grid, the corner of a paper page. The out clip grows them back. The speaker is the footage you pick, else a cut-out person, else the biggest footage. | any layer | Direction, Shrinks, Size, Where, Corner radius |
| **Carousel** | The layers inside the group ride a tilted ring round its centre and turn, nearer ones bigger and brighter: reel covers, screenshots or products circling the speaker. Show only the far side (a copy under a cut-out person) or only the near side (a copy over them), so the cards pass behind the person. | group | Radius, Tilt, Turns, Start angle, Show |
| **Orbit around** | Circles round its own place on a tilted ring, smaller and dimmer on the far side: icons orbiting a head, logos round a product. Place it where the centre of the orbit should be. | any layer | Radius, Flatness, Turns, Start angle |
| **Snap zoom** | A sharp punch-in on a point of the picture (the face, a detail), then held; out, it snaps back. On a talking head, on the punchline. | footage, image, shape, group | Direction, Zoom, Towards (across), Towards (down) |
| **Digital zoom** | A camera's digital zoom: the picture steps in with a blur as the focus hunts, inside a recording frame (corners, REC, the zoom readout). | footage, image | Direction, Zoom, Towards (across), Towards (down) |
| **Portal** | The picture shrinks into a ringed circle in a corner, picture in picture (out), or grows back out of one to fill the frame (in): make room for a demo, then come back. | footage, image | Direction, Corner, Circle size, Ring colour |
| **Follow the face** | Keeps the layer on the face in a piece of footage while the clip runs: a circle drawn round it (live markup), a label above the head, captions below it, icons orbiting it. The footage needs its face found first (Footage, Follow the face, in the AI Dev Kit). | text, shape, image, 3D, group, line, cursor, captions | Footage, Where, Gap, Grow and shrink with the face |
| **Turn** | Turns into place in 3D, around the vertical or horizontal axis, as if on a hinge through its middle. | any layer | Direction, Axis, Angle, Depth |
| **Scroll** | Scrolls a tall screenshot inside its frame (or pans a wide one across), from one point to another. Make the frame shorter than the picture. Repeat makes it endless: the picture follows on from itself, and 0 to 100 is one full pass, so a looping ending joins up seamlessly (use the None ease for a steady speed). | image | From, To, Direction, Repeat (endless) |
| **Custom code** | Your own GSAP code, for an effect no preset covers. It only runs where the page allows custom code (the Studio, downloaded pages and embeds; in WordPress, pages by authors trusted with unfiltered HTML). | any layer | Code |
| **Layer explode** | The layers of a group come apart in depth while the view turns, showing how the frame is built: footage, captions, sound, graphics. Out: they collapse back into one picture. | group | Direction, Space between layers, Turn, Tilt |

## Emphasis

| Preset | What it does | Works on | Settings |
|---|---|---|---|
| **Wave** | A ripple runs through the letters: each one hops and settles. | text | Height, Stagger, Rhythm |
| **Pulse** | Swells and settles, a set number of times. | any layer | Scale, Times |
| **Shake** | A quick, jittery side-to-side shake that dies away. | any layer | Strength |
| **Float** | Drifts gently up and down, like it is floating. | any layer | Height, Cycles |
| **Recolour** | Changes the text colour, or a shape’s solid fill, to a new colour. | text, shape | Colour |
| **Glow** | A neon glow lights up around the letters (or the outline) and stays on. Flicker makes it catch like a neon tube. | any layer | Direction, Colour, Size, Strength, Flicker |
| **Burst** | A one-off burst of sparks, shards, dots or rings from the layer on a hit. Land it with a sound and the word it punctuates. | any layer | Kind, How many, Reach, Colour, From X, From Y |
| **Make solid** | A dashed outline closes up into a solid one, for something becoming ready. | shape | Direction |
| **Strike** | A line is drawn through it, then it falls away, crossed out ("not this one"): an app icon struck off, a wrong answer, an old way of doing things. | any layer | Direction, Colour, Thickness, Tilt, Then it falls away |
| **Stamp** | A rubber stamp slams down on it with a jolt and inky, worn edges: "APPROVED", "REJECTED", "SOLD OUT", "PAID". The words, colour, tilt and size are yours; the out clip lifts it off. Pairs with the Rubber stamp sound. | any layer | Direction, Words, Ink, Tilt, Size |
| **Tape label** | A strip of tape with a short handwritten line is slapped on at a slant, as on a moving box or a chest: "FRAGILE", "DO NOT OPEN", "Day 1", "Before". Torn ends, your words, tape colour and tilt; across the middle, the top or the bottom of the layer. The out clip peels it off. | any layer | Direction, Words, Where, Tape, Writing, Tilt, Size |
| **Lock-on brackets** | Four corner brackets snap onto the speaker’s face and track it while the clip runs, with an optional small label above ("TARGET", "THIS GUY", a name), and the picture pushes in gently towards the face. Uses the footage’s face path (Follow the face, in the AI Dev Kit); without one it locks onto the middle of the frame. | footage | Label, Colour, Push in, Room round the face |
| **Freeze frame** | The footage freezes on a frame with a quick flash, a hand-drawn arrow and a short note draw themselves on to point at something, then the video plays on from the same frame. Set where the arrow points (across and down, in % of the layer) and which side the note sits. | footage | Note, Points at (across), Points at (down), Note on the, Colour |
| **Jiggle** | The phone home-screen wobble: quick, slight back-and-forth tilting, as before a delete or to say "you can change this". | any layer | Tilt, Wobbles a second |
| **Tick** | A tick drawn in a circle beside it: a checklist item done. Give each item of a list this in turn for a checklist that ticks off. | any layer | Direction, Side, Colour |
| **Colour grade** | A colour grade fades in on the picture (not on words over it): black and white, noir, warm, cool, film, vivid, faded, teal and orange. | footage, image, shape, group | Direction, Look |
| **False colour** | The picture's brightness shown as a colour scale, fading in like a grade: a thermal camera (cold purple to white hot), an X-ray (bright where it is dense, on blue) or night vision (green phosphor). | footage, image, shape, group | Direction, Look |
| **Grade wipe** | A colour grade sweeps across behind a line with a handle, before on one side, after on the other: a grade slider (across), a mood curtain (down). It stays graded when the line has passed. | footage, image, shape, group | Direction, Look, Sweep, Before and after labels |
| **Liquid glass** | A lens of liquid glass glides across the picture, blurring, brightening and saturating what is under it, with a bright rim and a slight wobble. | footage, image, shape, group | Size, From (across), From (down), To (across), To (down) |
| **Sticker outline** | A white outline grows round the shape with a soft shadow and a slight pop, like a cut-out sticker: a person cut out of footage on a coloured backdrop (paper cut-out), a logo, an icon. | footage, image, shape, text, 3D, group | Direction, Outline, Colour |
| **Sheen** | A band of light sweeps across once. Best after the layer has settled. | shape, image, footage | Angle, Width, Strength, Colour |
| **Select box** | Draws a coloured box with square corner handles around one word (or a few) of the text, like a selected object in a design tool, and tints the word to match. The key word of a headline. | text | Direction, Word, How many words, Colour, Tint the words, Corner handles, Padding, Line width |
| **Silhouette** | The layer in one flat ink with its outline kept: a figure against a sunset, a shadow puppet. The nearly white parts (eyes, teeth, a highlight) can stay in a second colour so a face still reads. Works on any layer, and a mascot keeps blinking and talking inside it: its mouth stays light. | any layer | Ink, Keep the light parts (eyes, teeth), Their colour, How light counts as light, Blend in and out, Stay after the clip |
| **Pixel art** | The layer in square pixels with hard edges, like a 16-bit game sprite, for as long as the clip lasts (Pixelate only resolves in or out). A short palette is optional. Works on any layer, and a mascot keeps talking and blinking in pixels. | any layer | Pixel size, Short palette: shades of each colour (0: off), Grow in and out, Stay after the clip |
| **Line drawing** | The layer as its outlines only: a line wherever two colours meet and round its outer edge, in one line colour, see-through between the lines or filled with one colour. White lines make a blueprint, dark lines a pencil drawing. Best on flat drawn art (a mascot, an icon, an illustration); a photo gives a busier drawing. | any layer | Line colour, Fill (empty: see-through), Line weight, Detail, Blend in and out, Stay after the clip |
| **Risograph** | Risograph print: halftone dots over the layer and a second ink printed slightly out of register. | image, footage, shape, text, group | Direction, Dot size, Second ink, Misregistration |
| **Code body** | The picture redrawn in characters: each cell a letter as bright as the picture under it, in its own colours or one ink. Code and binary characters flicker like a readout. On a person cut out of the footage, the person turns into code. | footage, image | Characters, Your own characters, Colour, Ink, Background (empty: see-through), Character size, Stay after the clip |
| **Engraving** | The picture as a banknote engraving: rows of fine lines that swell where it is dark and ripple with its shapes, in one ink on paper, optionally framed in an engraved oval. Pair it with an odometer for a money moment. | footage, image | Ink, Paper (empty: see-through), Lines, Ripple, Engraved oval frame, Stay after the clip |
| **Manga ink** | An impact frame: the picture in black ink on white paper, mid-tones in screentone dots, outlines inked, with speed lines bursting from behind. Put a big word on top for the hit. | footage, image | Ink level, Ink, Paper, Speed lines, Number of lines, Stay after the clip |
| **Low poly** | The picture rebuilt from flat triangles, each the colour of the picture under it and lit a little differently from its neighbours, like a 1990s 3D game. Transparent parts stay transparent, and a colour for the edges draws the wireframe. | footage, image | Triangle size, Unevenness, Light and shade, Edges (empty: none), Stay after the clip |
| **Clone row** | Copies of the picture appear one by one on either side, a little smaller and darker each step, all playing. On a person cut out of the footage: a row of clones behind the speaker. | footage, image | Direction, Clones on each side, Spacing, Each step smaller, Each step darker |
| **Rack focus** | The layer drifts out of focus (or into it), like a lens pulling focus. On the footage behind a cut-out person, the background softens while the person stays sharp. | footage, image, shape, text, group | Blur at the start, Blur at the end |

**Smoother colour (player 0.0.48 and later).** Recolour, and every gradient fill, blend through OKLab, a colour space
built around how people see: the colours in between stay clear instead of passing through grey (blue to yellow no
longer goes muddy in the middle). A gradient that names its own colour space (`linear-gradient(in srgb, …)`) keeps it,
and browsers too old for it draw the gradient as before.

<img src="/img/kinetic-scenes/colour-blending.jpg" alt="Three gradients each blended three ways: the old way (left) with a grey middle, OKLab (centre) smooth and clear, OKLCH (right) vivid but with hard seams" width="640" />

*Left: the old blending, grey in the middle. Centre: OKLab, what the player uses. Right: OKLCH, more vivid but with hard
seams where its colours fall outside what a screen can show, which is why it was not chosen.*

## Cursor and tours

| Preset | What it does | Works on | Settings |
|---|---|---|---|
| **Move to** | The cursor travels to a layer (a point on it, in % of the layer: 50 / 50 is its centre) along a gentle curve with a pointer's easing, or to a point on the stage when no layer is given (beyond the edges to leave). Over a link or a button it turns into a pointing hand as it arrives. | cursor | To layer, Point across it, Point down it, Or stage X, Or stage Y, Curve, Pointing hand |
| **Click** | The cursor presses: it dips, a ring ripples out from the tip and the layer under it dips too, all on the same frame. Give it a click sound, and start what the click causes on its last frame. | cursor | The layer under it dips |
| **Drag** | The cursor holds the button down and drags, as a crosshair, to a layer (a point on it, in % of the layer: 100 / 100 is its bottom-right corner) or a point on the stage, in a straight line. Move it to the top-left corner first and put Build: draw on that layer over the same seconds: the cursor draws the box. | cursor | To layer, Point across it, Point down it, Or stage X, Or stage Y |
| **Type** | The cursor stays where it is as a text I-beam while text is typed (put Typewriter on the text layer over the same seconds). Give it the Typing sound. | cursor | – |
| **Build: draw** | The layer is drawn as a box in a design tool: an outline grows from its top-left corner with corner handles and a live W x H badge over a grey placeholder, then the layer appears (swept in top to bottom, or faded) as the placeholder melts away. Reveal "none" leaves the layer to the next clip (Typewriter types into the drawn box). With a Cursor dragging over the drawing part it looks hand-drawn; Tools › Build with cursors does it for a whole scene. | text, shape, image, footage, 3D, group, line, diagram, code, list, Lottie | Outline colour, Part spent drawing, Then, Placeholder, Size badge |
| **Before and after** | A second picture of the same screen takes over (the menu opened, the setting saved): cut on the frame a click lands, or a quick fade or wipe. Several on one picture step through screens. | image | Picture after (address or data URL), Change |
| **Spotlight** | Everything but this layer dims, with a rounded window around it, and stays that way until an Out clip. Follows the layer through camera moves. | any layer | Direction, Room around it, Corners, Shade |
| **Magnify** | The layer comes forward, larger, on a soft shadow (with a coloured ring if you give one), and stays that way until an Out clip. Made for a piece cut out of a screenshot: the option being talked about lifts off the screen. | any layer | Direction, Size, Shadow, Ring colour |
| **Callout** | A labelled pill beside this layer, joined to it by a short line, saying what it is ("Save your changes here"). Stays until an Out clip. | any layer | Direction, Label, Side, Distance, Colour, Text size |

## Scene transitions

| Preset | What it does | Works on | Settings |
|---|---|---|---|
| **Shatter** | The picture cracks from a point and breaks into shards that fly apart and fall (out), or fly together into place (in). With the person cut out above it, the background breaks while they stay: a frame break. | footage, image | Direction, Impact (across), Impact (down) |
| **Paper tear** | The sheet tears across the stage with a pale ragged edge; the next scene is revealed behind the rip. | any layer | Direction, Ragged edge, Torn edge, Edge colour |
| **Page turn** | The scene turns like a page from its left edge, with a soft shadow, uncovering the next one. | any layer | Direction |
| **Tape pull** | A strip of masking tape is pulled across the stage, taking the old picture with it. | any layer | Direction, Tape colour |
| **Slash** | A glowing diagonal line sweeps across the stage; the scene appears (or disappears) behind it. | any layer | Direction, Slant, Line colour, Glowing line |
| **Flash** | A burst of light: the scene cuts at its brightest moment. | any layer | Direction, Colour, Strength |
| **Dip to colour** | The screen fills with a colour, holds a beat, and opens on the next scene. | any layer | Direction, Colour |
| **Whip pan** | One fast camera swing: the scene speeds away with a blur along the move and the next arrives from the same side at the same speed, settling into place. Light streak flares across the screen on the cut to hide the join. | any layer | Direction, From, Distance, Blur, Light streak, Streak colour |
| **Zoom through** | The scene rushes past the camera, or approaches from the distance. | any layer | Direction, Zoom, Blur |
| **Light streak** | A horizontal flare of light races across the screen and the scenes swap at its brightest. | any layer | Direction, Colour, Sweeps from |
| **Glitch** | Slices jump and colours split for a few frames, then the cut, like a broken signal. | any layer | Direction, Intensity |

## Ambient and backgrounds

| Preset | What it does | Works on | Settings |
|---|---|---|---|
| **React to music** | Breathes with the music: its loudness or its bass gently drives a glow, a slight scale or brightness. Find the music’s beats first (in the music clip’s settings). Use it on one or two things, never as equaliser bars. | any layer | Follows, Drives, Amount, Glow colour |
| **Marching outline** | The dashes of a dashed outline travel round it while something is working. Give the shape an outline and a dash length. | shape | Speed |
| **Tunnel** | The room tunnels away: the picture drawn inside itself as rings (ovals or frames), each a little darker and turned, rushing away into a dark centre. Put it on the room behind a cut-out person for a "down the rabbit hole" moment. | footage, image | Rings per clip, Twist, Darker towards the centre, Rings, Stay after the clip |
| **Projected film** | Old projected film for as long as the clip lasts: grain, flicker, a vignette and the sprocket holes of the film strip running past (turn them off for a plain film look). | footage, image, shape, group | Sprocket holes, Grain, Flicker |
| **Copies** | The picture in copies, all playing: a grid, a contact sheet filling up frame by frame, a picture dive (the frame inside the frame inside the frame, the camera diving in) or a feed of cards scrolling past. | footage, image | Kind, Columns, Rows, Gap, Background, Stay after the clip, Feed: cards scrolled |
| **Drift** | A slow, steady move and scale creep that keeps a held frame alive. | any layer | Move X, Move Y, Scale to, Rotate |
| **Gradient flow** | A shape’s gradient fill flows across it and back. Give the shape a gradient fill. | shape | Direction, Cycles |
| **Particles** | A field of small dots rising, falling or drifting inside the shape. Clear the shape’s fill to show the particles on their own. | shape | Count, Size, Speed, Direction, Colour, Twinkle |
| **Hand-drawn** | The shape is redrawn with wobbly pencil lines and a scribbled fill. It holds for the rest of the layer; each shape keeps its own scribble, on every play and export. | shape | Fill, Roughness, Bowing, Line weight, Scribble gap, Scribble angle, Line colour, Fill colour, Redraws per second |
| **Painted** | The shape or line is painted with real brushes: a pencil, ink, marker, charcoal, crayon or pastel outline over a watercolour wash, a flat wash or hatching. It holds for the rest of the layer and paints the same on every play and export. Paint on above 0 paints it on over that part of the clip: the outline is drawn round while the colour blooms in. | shape, line | Brush, Fill, Outline, Paint on (part of the clip), Outline colour, Paint colour, Brush size, Watercolour bleed, Paper texture, Paint strength, Hatching gap, Hatching angle, Variation |
| **Cut paper** | Construction paper: a hand-cut edge, a fine grain and a shadow lifting it off the layer below. It holds for the rest of the layer. On text with a pill it makes a torn paper tag. | any layer | Rough edge, Paper grain, Shadow, Re-cuts per second |
| **Line boil** | Hand-drawn cel animation: the outlines wobble a little on every drawing, redrawn a few times a second, for as long as the clip lasts. | any layer | Wobble, Drawings per second |
| **Liquid blob** | The shape flows from one organic blob into the next, as if it were poured: liquid and morph styles. | shape, image, footage | Speed |
| **VHS / CRT** | An old tape or tube for as long as the clip lasts: scanlines, colour bleeding into red and blue fringes, a vignette, a jittering frame and a tracking band rolling down. | image, footage, shape, text, group | Colour bleed, Jitter, Tracking band |
| **Text ring** | The letters travel round a tilted ring, nearer ones bigger and brighter: words orbiting a head. For a ring that passes behind a cut-out person, use two copies of the text: one behind the person showing the far half, one in front showing the near half. | text | Show, Ring size, Tilt, Turns a second, Share of the ring the text fills |

## Code

| Preset | What it does | Works on | Settings |
|---|---|---|---|
| **Type code** | Types lines of the code in, character by character with a caret, in a natural rhythm: quick within a word, a beat at punctuation and new lines, indentation arriving with the line. The lines are hidden until typed. Several clips can type a file part by part, in step with a voice-over. Suggest shows an autocomplete popup while longer words are typed. | code | From line, To line (0 = the end), Autocomplete popup |
| **Change code** | Turns the code into a new version the way a person would edit it: each changed part is selected and deleted, then the new text is typed in its place, and lines slide to make room or close up. Give the whole new version; only what differs is touched. | code | New version, Autocomplete popup |
| **Highlight code** | Marks lines with a coloured band, or one word on a line with a box (give the word in Word). Stays until an Out clip for the same line. | code | Direction, Line, To line, Word, Which one on the line, Colour |
| **Run code** | Presses the Run button and shows the output in a panel under the code, one line at a time over the clip. | code | Output, Panel height (lines, 0 = fit) |
| **Code note** | A pill beside a line of the code, joined to it by a short dashed connector, explaining it ("sc.nextLine() reads the text into name"). Stays until an Out clip for the same line. | code | Direction, Line, Note, Side, Colour |

## 3D

| Preset | What it does | Works on | Settings |
|---|---|---|---|
| **Spin 3D** | The object turns around one of its axes, a set number of times. | 3D | Axis, Turns |
| **Tumble in** | The object tumbles into its pose from a turned, smaller start (or tumbles away). | 3D | Direction, Turn, Tilt, Start scale |
| **Orbit** | The camera circles the object, rising or dipping as it goes. | 3D | Around, Rise |
| **Open lid** | A laptop's lid opens to its angle from closed (or closes). 3D devices only: put it on a laptop. | 3D | Direction |
| **Camera push** | The camera moves in from further away (or pulls back out). | 3D | Direction, Start distance |

## Custom code

**Custom code** runs your own GSAP code for an effect no preset covers, with the layer (`el`), the scene timeline (`tl`),
`gsap`, and the clip's start (`at`) and `duration`. Because it is real JavaScript it runs only where the page allows it:
the Studio, your own downloads and embed codes (which add `data-upw-allow-code`, and the Export window says so), and
WordPress pages whose author may publish unfiltered HTML. Elsewhere the player skips it and plays the rest; a clip that
throws is logged and skipped. AI assist never writes one.
