---
sidebar_position: 11.2
title: AI agents and projects
description: Connect your AI agent (Claude Code, Codex, Cursor) to Kinetic Scenes through the AI Dev Kit. Projects are folders on your computer that you and the agent share; the agent records, narrates, adds music and checks frames, you watch each step in the Studio and export.
keywords: [kinetic scenes, ai agent, claude code, mcp, workspace, projects, explainer video, screencast]
---

# AI agents and projects

There are two ways to work with AI in Kinetic Scenes.

| | **AI assist** (in the Studio) | **Your AI agent** (through the AI Dev Kit) |
|---|---|---|
| Setup | the AI Dev Kit | the AI Dev Kit, plus an agent such as Claude Code |
| Good for | quick ideas and small changes to the scene in front of you | whole videos: explainers, tutorials, reels, promos |
| What it can do | write and change the scene | record your screen, narrate with your own voice, make music, check every frame, fix what it finds, and change the scene |
| Where the work lives | this browser, or the open [project](#projects) | a project folder on your computer |

AI assist sends one request at a time and gets one scene back. An agent works in steps with the kit's tools, the way a
person would: it records, listens back, looks at frames and fixes what it sees. For a finished video, connect your agent.

## Projects

A **project** is a folder on your computer, kept by the AI Dev Kit:

```
Documents\Kinetic Scenes\          ← the workspace (you can choose another folder)
  Product launch\                  ← a project
    scene.json                     ← the scene
    notes.md                       ← the plan, what was decided, what is left
    media\                         ← footage, voice, music, pictures
    renders\                       ← exported videos
```

In the Studio, **File › Projects…** lists them. Open one, or turn the scene in front of you into a new project. The
project's name shows at the top right, beside Undo, with *saved* or *saving*; click it to open the Projects list.

- **It saves as you work** into `scene.json`. **File › Save** saves at once; **File › Download a copy** still downloads the
  scene file.
- **Changes made in the folder appear in the Studio at once.** When your agent edits `scene.json` or adds media, the open
  project updates and a note says so. **Undo** goes back.
- **Media plays from the folder.** Footage you add while a project is open, music and voice-overs are written into
  `media\` when the project saves, so the scene file stays small and a project can be copied or backed up as a folder.
- If the scene changed in the folder at the same moment you edited it, the folder's version wins and your edit is one
  Undo away.
- The Studio reopens the last project the next time you visit, and `kinetic-scenes.unysonplus.com/?project=<name>` opens a
  project directly (the link an agent gives you).

Without the AI Dev Kit running, the Studio works as before: the scene is kept in this browser.

**A project needs the kit running to play.** Its pictures, footage and voice stay in the project's folder on your
computer, and the kit hands them to the Studio (a website cannot read your files by itself). So when you open a project
link and the kit is not running, a notice over the stage says **Start the AI Dev Kit to play this project**, with how
to start it (`start.bat` on Windows, `start.command` on a Mac), a link to get the kit, and how to set it up. When the
browser is the reason (it blocks the site from reaching apps on your computer, Safari's one-time step, or a kit too old
for projects), the notice says that instead.

- **The page refreshes by itself** as soon as the kit answers, and the project opens with everything in it.
  **I started it: check now** looks at once; refreshing the page (F5) does the same.
- **If the kit stops while a project is open** (its window closed, the computer slept), the notice comes back as
  **The AI Dev Kit stopped**: pictures and sound cannot load and changes cannot be saved until it runs again. When you
  have changed the scene meanwhile, the page does not refresh by itself, so nothing is thrown away without asking:
  refresh it once the kit is running.
- **Close** hides the notice and shows the words of the scene, as kept in this browser.
- **To show a project to someone who does not have the kit**, export the video, or put it on a web page with the
  Kinetic Scene element (a web export carries every file with it).

**Where the workspace is:** a `Kinetic Scenes` folder in your **Documents** folder, wherever your computer keeps it
(on Windows, Documents can be moved to another drive or to OneDrive, and the workspace follows it; on a Mac it is
`~/Documents`). To use another folder, click **Change…** in File › Projects and pick it in your computer's folder window
(**Back to Documents** undoes it). Projects already made stay where they are: move their folders if you want them there
too. An administrator can also fix the folder with `KINETIC_WORKSPACE` when the kit starts.

## ChatGPT, Gemini and other chat apps

Kinetic Scenes works with ChatGPT in two ways.

- **In the ChatGPT app or website (no setup):** ask it to make a Kinetic Scene. It reads the scene format from the
  app's published skill (`kinetic-scenes.unysonplus.com/llms.txt` points it there) and answers with the scene as one
  block of JSON. On a computer, open [Kinetic Scenes](https://kinetic-scenes.unysonplus.com/), close the start box,
  open the **Scene file** tab on the right, select all its text and paste the scene over it: it applies as soon as it
  is valid. If the tab lists problems, paste them back to ChatGPT and ask for the fixed file. (Or save the JSON as
  `scene.json` and use **File › Open…**.) This route has no pictures you don't already host, no voice-over,
  music, checks or video export from the chat: those need the kit.
- **Codex, ChatGPT's coding agent (the full set of tools):** with the [AI Dev Kit](/ai-dev-kit) running, Codex gets
  the same Kinetic Scenes tools as Claude Code (projects, voice-overs, stock footage, cut-outs, checks, stills,
  rendering). The kit connects it for you (step 2 below writes `~/.codex/config.toml`). Codex signs in with your
  ChatGPT plan. AI assist inside the Studio can use your ChatGPT plan too: pick **ChatGPT subscription** as the kit's
  AI (it runs through the `codex` command).

The same goes for Gemini, Claude in a browser and any other chat app: the paste route works with any of them.

**On a phone** you can look around Kinetic Scenes and play scenes, and the start box says so, but making and editing
scenes needs a computer: the editor is built for a mouse and a big screen. Someone who finds Kinetic Scenes from a chat
on their phone can come back to the same address on a computer.

## Connect your agent

1. Install and start the [AI Dev Kit](/ai-dev-kit) (see [Set up AI for Unyson+](/guides/set-up-ai-for-unysonplus)).
2. **The first time the kit starts, it asks whether to connect the AI agents it finds** (Claude Code, Cursor, Codex). Say
   yes and it registers the Kinetic Scenes tools with each, and adds the Kinetic Scenes skill to Claude Code. To do it
   later, or to see what it would change first, run `node studio-cli.mjs connect` in the kit's
   `tools/design-capture` folder (`--yes` to apply). By hand, for Claude Code:

   ```
   claude mcp add kinetic-scenes -- node <kit>/assembled/UnysonPlus-Capture-Service/tools/design-capture/studio-mcp.mjs
   ```

   Other agents that use MCP (Codex, Cursor) take the same command in their own MCP settings.
3. Ask for the video: *"Make a 60-second vertical explainer of our page builder in my voice, as a Kinetic Scenes
   project."* The agent writes into a project, gives you its link, and you watch it fill in.
   It does not render the video until you ask: you preview it in the Studio, ask for changes, and export it
   yourself (or ask the agent for the file) when it is right.

Once your agent has used the kit's Kinetic Scenes tools, the Studio shows it as connected (*Connected: Claude Code*, with
when it was last active) in AI assist and in File › Projects.

**Project notes.** Each project keeps `notes.md`: the plan, what was decided and what is left. Open it with
**File › Project notes…**: it saves as you type, and what your agent adds appears while it is open. Agents read the notes
before working on a project and add a line when something is decided or done, so the next session (or another agent)
carries on where the last one stopped.

The tools the agent gets (46 in all), by what they are for:

- **The workspace:** `project_list`, `project_save`, `project_notes`, `scene_save` and `scene_link` (a link that opens the
  scene in the Studio).
- **Making and checking a scene:** `scene_guide` (how to make a good scene), `scene_check`, `scene_inspect`,
  `scene_stills` (it looks at frames), `scene_timeline` (frames, sound wave, every spoken word at its time and the words
  on screen in one picture, with pauses inside a phrase marked), `scene_review` ([a storyboard, the fast moves up close
  and a frame for each point of the brief](./video-checks.md#review-in-one-go)), `scene_render`, `scene_batch` ([one video per row of a
  spreadsheet](./batch-videos.md)), `scene_from_beats` ([a reel from a few beats](./beats.md)), `scene_swarm`
  ([build with cursors](./build-with-cursors.md)), `scene_line_chart` ([line charts](./line-charts.md)), `scene_physics` ([drop with physics](./sketch-and-physics.md)),
  `scene_compose` (a score composed to the scene), `scene_breakdown` ([how a reel was made](./breakdown.md)) and
  `scene_interchange` (the cut for another video editor), `scene_translate` (a copy of the project in another language,
  see [Translate](./translate.md)) and `scene_web_export` (the scene made light to play live on a web page, see
  [Web export](./web-export.md)).
- **Screencasts:** `screencast_narrate` (the voice-over written from a recording), `screencast_voice` (each line spoken
  and checked) and `screencast_guide` (a written step-by-step guide): see [Screencasts](./screencasts.md#the-voice-over-and-a-written-guide-from-the-same-take).
- **Video:** `video_check` (a finished video checked: every voice line heard, black frames, loudness, clipping; renders
  run it on their own), `video_join` ([chapters into one long video](./long-videos.md)), `video_highlights` (a reel from
  a long video), `video_reference` ([the rhythm of a reel you like](./reference-rhythm.md)), `video_like_this` (a brief
  from a video you like) and `video_listen` (a [second listener](./second-listener.md), only with your say-so).
- **Sound and voice:** `voice_over` (a script spoken into one file, with its word times), `voice_best_take` (the best of
  several takes of a line), `footage_cleanup` (recorded speech without false starts, um / uh and long pauses),
  `audio_beats`, `audio_transcribe`, `audio_separate` and `audio_identify` (the sounds heard and when).
- **3D and media:** `object_from_description` (a 3D object designed from a description), `blender_model` and
  `blender_render` ([Blender](./blender.md)), `stock_search` ([free stock media](./stock-media.md)) and `image_cutout`
  (the subject of a photo cut out of its background, see [Photo cut-outs](./photo-cutouts.md)).
- **Mascots:** `mascot_list` (your mascots and the sample ones), `mascot_copy` (one placed in a project) and
  `mascot_direct` (poses pinned to words of the voice-over), see [Mascots](./mascots.md).
- **The kit itself:** `kit_doctor` (a check of this computer) and `ffmpeg_install` ([FFmpeg](./ffmpeg.md)).

Agents that run commands also have the kit's command line: `studio-cli record`, `screencast`, `narrate`, `voice` and
`guide` (a recording, its voice-over and a written guide, see [Screencasts](./screencasts.md)), `join` (chapters into
one video, see [Long videos](./long-videos.md)), `music` and `project`.

AI assist can also run Claude Code this way from inside the Studio: see [Work in steps](./ai.md#work-in-steps-with-a-project-and-claude-code).

For what each check and clean-up tool does, with examples, see [Checks and clean-up for videos](./video-checks.md).

## Exporting

Export from the Studio as usual (**Export › Video**). With the AI Dev Kit running, the video is rendered on your computer,
frame by frame.
