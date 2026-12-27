---
sidebar_position: 11
title: AI
description: AI in Kinetic Scenes — AI assist through the AI Dev Kit on your own computer, plan first, explainers and tutorials with a voice-over, look and fix, quick scenes from a website, Edit my video, the published skill, the CLI and MCP tools, and WebMCP.
---

# AI

The AI runs through the [AI Dev Kit](/ai-dev-kit) on your own computer, using your own AI subscription (Claude through
Claude Code, ChatGPT through Codex, Cursor) or a local model. The Studio sends the request to the kit and the kit sends a
scene back. The Studio's server needs no AI keys and runs no AI calls, so there is no per-use cost to cover.

For whole videos (screen recordings, your own voice, music, frame checks), connect your own AI agent instead: see
[AI agents and projects](./ai-agents.md). AI assist is for quick ideas and small changes.

The AI writes a **scene file, not code**. It chooses presets from the catalogue and fills in their settings, so everything
it makes lands on the timeline as ordinary clips you can move, trim and change by hand. It never writes a custom code clip.

## AI assist

The **✦ AI assist** button at the bottom right of the stage opens the chat.

<img src="/img/kinetic-scenes/ai-assist.png" alt="AI assist, connected through the AI Dev Kit" width="440" />

- **What to change:** **This scene**, **Selected** (only the layers you selected) or **New scene**.
- **Settings** (the gear at the top of the panel): the **Style** to follow (a [style](./stage.md#styles), or none: the AI
  decides), the **Voice** for **Build with a voice-over**, and **Look and fix** (after building, the kit renders each part
  once it has landed and the AI fixes what it sees, below). A line under the scope buttons shows what is chosen; click it to
  change it. The connection shows as a green dot in the header, with the AI's name in the settings.
- Every answer is **one undo step**, with a **Go back to before this** link and a Check scene count; **Fix with AI** in the
  Check tab sends its findings to the AI.
- The rules the AI follows and the rules Check scene measures are the same, so its scenes start close to clean.

**Connecting.** Start the AI Dev Kit (start.bat or start.command). Browsers ask before a website may reach apps on your
own computer ("…wants to access other apps and services on this device"): choose **Allow** once. The kit answers only the
Studio's own address, so other websites cannot use your AI. The panel names the AI at work.

### From the AI Dev Kit's Chat

You can also ask for a scene in the **AI Dev Kit's dashboard › Chat**. When you confirm, the Chat gives you a link; it
opens Kinetic Scenes with your request already in AI assist, making a new scene. The link works once, for an hour, on
the computer the kit runs on (the kit must be running when you open it). An expired or already-opened link says so.

## Make one like this

**AI › Make one like this…**: give a video you like (yours, or one you admire), say what yours is about, pick a length,
and **Make mine**. The AI Dev Kit works out how the video is made, in about half a minute:

- **Measured:** its cuts, every moment something changes, its sections (hook, beats, ending) and its pace, fitted to
  your length;
- **Seen:** the AI looks at one frame of each shot and writes a brief: the structure and what each part does, the
  pacing, how text is used (how many words, weight, case, placement, how it enters), cuts and motion, the look, and
  what the pacing suggests for music.

AI assist then makes **your** scene to that shape (with three directions and the plan first, if they are on), putting
a cut, a reveal or a new line of text on each of the reference's moments. Only how the video is made carries over:
never its words, names, logos, people or footage. It can't hear the reference, so it suggests the kind of music from
the pacing; pick the track yourself (Sounds or Make music). Agents: `studio-cli like-this video.mp4 --seconds 20`,
MCP `video_like_this`. To use the reference's timing alone, see [Reference rhythm](./reference-rhythm).

### From a link

Instead of choosing a file, **paste a link** to the video in the same window:

- **A direct link to a video file** (an address ending in `.mp4`, `.webm` or `.mov`, or a server that sends a video)
  works with nothing else to install.
- **A video page** (YouTube, YouTube Shorts, Instagram, TikTok, Vimeo and the many other sites it knows) needs
  [yt-dlp](https://github.com/yt-dlp/yt-dlp), a free downloader you install yourself; the kit uses it when it is on
  your computer and says so when it is not. The kit **reads the video's captions first**, so the brief knows its words
  (to learn from, never to reuse), then fetches the video at 720p at most.
- Whatever is fetched goes to a temporary folder and is **deleted as soon as it has been studied**: a reference is
  learned from, never kept or reused. Addresses on your own computer or network are refused.
- It takes a minute or two (the download, then the half minute of working it out).
- Only study videos you may use for reference.

Agents give `url` instead of `file` to `video_like_this` and `video_reference`.

## Watch a video (for agents)

An agent can look at any video before it describes, cuts or remakes it: the MCP tool **`video_watch`** returns frames
from it, chosen within a budget, each with its time and the words spoken around it, plus the whole transcript.

- **The budget** (`frames`, default 12, at most 40) is spent where it matters: moments you name (`at`, in seconds)
  first, then each time a cue word or phrase is spoken (`cues`), then a frame just after every cut (each new shot),
  then even spacing for what is left.
- **A focus range** (`from`, `to`) looks at one part only, for example the first five seconds of a hook.
- **The words** come from the video's own captions when it came from a link, else from the kit's speech recognition
  (`words: false` skips it).
- **A file or a link** (`file`, or `url` as above); a fetched video is deleted after.

For example, an agent checking a render's call to action asks for `frames: 4, from: 50, cues: ["subscribe"]`; one
learning a reel asks for `frames: 16` and reads the frames with their words.

## Ask before building

When you type a request for a **new scene** and it leaves out the **shape**, the **length** or the **voice**, AI assist asks
first instead of guessing. A card with a few quick choices appears in the panel:

<img src="/img/kinetic-scenes/ask-before-building.png" alt="AI assist's quick choices for a request about watercolour painting classes: Shape (Reel chosen), Length (30 seconds chosen), Voice-over (yes or no), Style (Flat vector, Watercolour and ink chosen, Whiteboard, or the AI chooses), and the Make it, Let the AI choose and Edit the request buttons" width="374" />

| Question | Asked when | Choices |
|---|---|---|
| **Shape** | the request names no shape (Reel, Shorts, TikTok, vertical, 9:16, square, YouTube, 16:9, a hero or a banner) | Reel (9:16), Video (16:9), Square (1:1) or Web animation |
| **Length** | it is a video and the request gives no length ("30 seconds", "a minute") | 15, 20, 30, 45 or 60 seconds, or the AI chooses |
| **Voice-over** | it is a video, the request says nothing about a voice (a voice-over, narrated, silent, music only), and the AI Dev Kit's agent can make one | yes, in the voice chosen in AI assist's settings, with music; or no, words on screen |
| **Style** | no style is chosen in AI assist's settings | three styles that fit the words of your request, or the AI chooses |

Nothing is asked about what your request already says: "A 30-second Instagram reel for my bakery with a voice-over"
goes straight to the plan. A web animation is never asked for a length or a voice, since it loops on a page.

- **Make it** builds it the same way the start screen does: the stage takes the shape, and the request carries the
  length, the voice and the style. It is ready once each question asked has an answer.
- **Let the AI choose** sends your request as it is, as before.
- **Edit the request** puts your words back in the box.

To stop the questions, turn off **Ask before building** in AI assist's settings (the gear). Requests from the start
screen, Check scene's **Fix with AI** and changes to an existing scene are never asked about. ChatGPT, Gemini and AI
agents get the same rule in their instructions: when a request leaves out the shape or the length (and, for agents,
the voice), they ask in one short message, at most three questions, then build.

## Three directions first

A new scene (**New scene**, making **A scene**) starts with **three directions** to choose from, before anything is
planned or built. Each is a card in its own colours and font, with its mood, pace and look, and the frame it opens on.
**Build this one** plans and builds the scene in that direction (with **Plan first** on, you still see and change the
plan before it is built). Not what you want? Say what to change and you get three more.

The cards are a sample of each direction's palette and type, not rendered frames, so they come back in the time of one
answer. Turn **Three directions first** off (next to Plan first) to go straight to the plan. Directions are for new
scenes only; explainers and tutorials start from their script.

## Point at the frame to change it

For a change to one thing at one moment, choose **Point** (next to *This scene* and *Selected*), move the playhead to
the moment, and click the thing in the preview. AI assist shows what it will change and when; write the change ("make
this green", "hold it a second longer", "say Book now instead").

<img src="/img/kinetic-scenes/ai-point.png" alt="AI assist with Point chosen: Changing Act 2 · Build at 11.4 s" width="398" />

- The AI is told the element, the moment, and to change **only that element**: every other layer, the sound and the
  timing of everything else stay as they were. The playhead stays where it was.
- Its answer lists **the values it changed** (a text, a size, a colour, a time, a clip's length) as fields: adjust any
  of them by hand without asking again. Each edit is one undo step.
- Point stays chosen while you click, so selecting the element doesn't switch you to *Selected*. One element at a time:
  for several, use *Selected*.

## Work in steps (with a project and Claude Code)

When a [project](./ai-agents.md#projects) is open and the AI Dev Kit's AI is **Claude Code**, AI assist can work in steps
instead of answering in one go: Claude Code runs as an agent inside the project's folder, with the Kinetic Scenes
tools. It reads the project notes, looks up the format, edits the scene, looks at the frames it changed, checks its work
and writes what it did into the notes. Each step shows in the chat as it happens, and the scene updates on the stage
every time it saves.

<img src="/img/kinetic-scenes/ai-assist-steps-working.png" alt="AI assist working in steps: the steps stream into the chat" width="400" />
<img src="/img/kinetic-scenes/ai-assist-steps-done.png" alt="The finished answer: what changed, what was checked, and the number of steps" width="400" />

- **Turn it on or off** in the AI assist settings (the gear): *Work in steps in the project*. The line under the request
  box says *In steps* while it is on. It is used for **This scene** and **Selected**; **New scene** still answers in one go.
- **What it may touch:** the files in the project folder, and the Kinetic Scenes tools (the guide, check scene, frames,
  the timeline, the notes, beats, transcription, voice-over, composed music and physics). It cannot run commands, reach the web, start other agents, render, or save anywhere else.
- **Stop** stops it; whatever it already saved stays, and **Undo** goes back step by step.
- A request takes about a minute (15 or so steps for a small change), using your own Claude subscription through Claude
  Code. With another AI in the kit (an API key, a local model), AI assist answers in one go, as before.

## Plan first

Turn on **Plan first** for a new scene and choose what you are making:

- **Storyboard:** the hook in the first two seconds, each act (its length, what appears, its layout, its entrance and
  transition), the ending and the sound.
- **Explainer:** the narration, split into segments, each naming what the screen shows.
- **Tutorial:** the same, naming the exact code typed or changed in each segment.

Adjust the plan in the chat, then **Build it**. When the request names a length ("a 20 second explainer"), the script is
kept to what fits in it (about 2.6 spoken words a second).

## Key frames first

A plan is words. Before it is built, **Show the key frames** (beside **Build it**, under the plan) draws each part of the
plan as one still frame in the real style: the layers, words, pictures, colours and layout that part will have once it
has landed, with nothing moving yet. They appear in the chat side by side, numbered and named after the parts.

- **Agree on the look first.** A wrong layout, a missing part or a style that does not fit shows up in one answer,
  before the whole scene is built and timed. Change the plan (in the box or by typing what to change) and click
  **Show the key frames again**.
- **Build it from the key frames.** Once frames are shown, the button reads **Build it from the key frames**: the AI
  animates the plan so that each part ends exactly on its frame (the same layers, words and positions), then adds the
  entrances, exits, timing, transitions and sound the plan describes.
- It is optional: **Build it** straight from the plan works as before.

<img src="/img/kinetic-scenes/key-frames.jpg" alt="Four key frames of a Blueprint explainer about bicycle gears: the question, the parts with callouts, a big and a small cog, and the takeaway with the ratio" width="640" />

The key frames take one answer (about two minutes with Claude through the AI Dev Kit), and the build from them another.
Your scene on the stage is not changed until you build.

## Explainers with a voice-over

For an explainer or a tutorial, **Build with a voice-over** has a free voice on your computer speak the approved script
(installed once, about 60 MB), times every word, and builds the scene on that clock, so each picture lands just before the
words that describe it. The voice-over stays editable in the scene's **Voice-over from a script** section.

## Look and fix

With **Look and fix** on, after building or changing a scene the kit renders the settled frame of every act and the middle
of every transition, and the AI looks at them with the Check scene report: cramped or unbalanced layouts, things
overlapping or cut off, text too small or too long, low contrast, an empty or cluttered frame, a muddy transition, a weak
ending. It returns only the layers it changes, and the result is checked again before you see it.

## A quick scene from a website

In a new scene, paste a website address under **Or start from a website**. The kit reads the site's real words, colours,
fonts and button labels and takes two screenshots; the AI builds an editable scene that shows the product in use, ending
on one of its real calls to action. Nothing is invented.

## Edit my video

With [footage](./video.md#footage) in the scene, **Edit my video** takes the footage's sound out and transcribes it (if it
isn't yet), then the AI adds captions and places 5 to 10 effects on the moments that suit them, each landing on its word:
a hook in the first two seconds, a snap zoom on a punchline, a grade on a change of mood, ticks on a list, the comment box
at the end. Footage, timing and sound stay exactly as they are; it only adds. Type what you want first to steer it.

It returns only what it adds, so the answer is short; how long the AI itself takes depends on the model chosen in the AI
Dev Kit (a faster model brings it under a minute).

## In video mode

AI assist follows the [video rules](./video.md#checks-for-video): the hook by two seconds, words out of the app's covered
areas, captions for a voice-over, a length that suits the platform, one camera move across every cut. A video it changes
stays a video, in the same formats.

## A skill for any AI

The workflow, the scene format, every preset, the motion rules and a checklist are published at
[kinetic-scenes.unysonplus.com/skill](https://kinetic-scenes.unysonplus.com/skill/) (and `llms.txt`), generated from the
Studio's own code so they never go stale, and copied into the AI Dev Kit. Any AI that can read a page can write a scene.

## Tools for agents

An agent such as Claude Code, Codex or Cursor can write a scene file directly and use the kit's scene tools to check it,
without the Studio open:

```bash
cd <kit>/assembled/UnysonPlus-Capture-Service/tools/design-capture
node studio-cli.mjs check scene.json          # validate + Check scene
node studio-cli.mjs inspect scene.json        # layers and clips in time, sound, key moments
node studio-cli.mjs stills scene.json         # a frame of each part once it has landed, with its layout measured
node studio-cli.mjs render scene.json --out scene.mp4   # --format webm|mov, --transparent, --cover, --blur, --composite
node studio-cli.mjs beats music.mp3           # tempo, beats and the strongest moments
node studio-cli.mjs transcribe voice.mp3      # every word with its time
node studio-cli.mjs separate clip.mp4         # the voice and the music as two WAV files
```

`stills` is the review step: one frame of every part at the moment it has fully landed, and a list of the layout problems
measured on each (words on words, ticks far from their words, uneven or off-centre lists, words crossing a panel). An
agent fixes those, then looks at each frame itself against the review list in the skill (alignment, spacing, panels,
balance, reading) before handing the scene over.

Add `--json` for machine-readable output. The same tools are a local MCP server, so the agent calls them as tools
(`scene_stills` returns the frames as images it can look at, `audio_separate` splits a clip), plus tools the command line
doesn't need: `scene_guide` (the scene format and the presets, so the AI writes valid scenes), `scene_link` (a Studio link
that opens the scene in the browser) and `scene_save` (writes a scene to a file). There are 40 in all: see
[the full list](./ai-agents.md). Every scene tool takes either a file path or the scene itself, so an
app without file access can still use them:

```bash
claude mcp add kinetic-scenes -- node <kit>/assembled/UnysonPlus-Capture-Service/tools/design-capture/studio-mcp.mjs
```

In **Claude Desktop** (or any MCP app), add the server to its MCP settings (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "kinetic-scenes": {
      "command": "node",
      "args": ["<kit>/assembled/UnysonPlus-Capture-Service/tools/design-capture/studio-mcp.mjs"]
    }
  }
}
```

Then ask for a scene in the conversation: it reads the guide, writes the scene, checks it, looks at the stills and gives
you a link that opens it in the Studio.

## Which AI does the work

AI assist (and every other AI feature in the Studio) runs on whichever AI the [AI Dev Kit](/ai-dev-kit) is set to. None
of them needs an API key or adds a bill: the kit uses a subscription you already pay for, through its own command on your
computer.

| Choice | What it uses | Needs on this computer |
|---|---|---|
| **Claude subscription** | Your Claude plan | The `claude` command (Claude Code) |
| **ChatGPT subscription** | Your ChatGPT plan | OpenAI's `codex` command |
| **Cursor subscription** | Your Cursor plan | The `cursor-agent` command |
| **Claude API** | A Claude API key, paid per use | The key, set in the kit |
| **Local model** | A model running on your own computer | A local model set up in the kit |
| **Your own endpoint** | Any OpenAI-compatible service you have an account with | Its address and key, set in the kit |
| **Automatic** (the default) | The strongest one that is available | |

- **To switch:** in the kit's dashboard, the **AI** picker at the top (*Which AI does the work*) lists each choice and
  whether it can run here; a choice that can't says why (for example, *The `codex` CLI is not on PATH*). The choice is
  saved and stays after a restart. Set it back to **Automatic** to let the kit pick again.
- **For scripts:** the `AI_BACKEND` environment variable (`claude-code`, `codex`, `cursor`, `api`, `endpoint`, `ollama`, `off`) wins
  over the saved choice.
- The AI assist settings show which AI is answering.

## An AI inside the open Studio

The Studio can also be worked on by an AI that lives in your browser, with no kit in between. Where the browser offers
**WebMCP** (a new web standard that lets a page hand its own tools to an AI in the browser), the Studio registers these
tools while it is open:

| Tool | What it does |
|---|---|
| `get_scene` | Reads the whole scene file (embedded pictures and sounds shortened) |
| `list_layers` | Lists the layers, bottom to top, with their ids, types, text, boxes and clips |
| `list_presets` | Lists every preset a clip can use, with its settings |
| `check_scene` | Runs **Check scene** and returns its report |
| `show_moment` | Moves the playhead to a moment, optionally selecting a layer, so you see what the AI means |
| `set_text` | Changes a text layer's words |
| `move_layer` | Moves or resizes a layer |
| `set_layer` | Changes a layer's own settings (fill, stroke, style, picture, start and end, link, hover) |
| `add_clip`, `update_clip`, `remove_clip` | Adds, changes or removes a preset clip |

Every change goes through the Studio's normal editing, so it shows at once on the stage and the timeline and each one is
a step in the undo history: **Ctrl+Z** takes back anything the AI did. Nothing needs setting up in the Studio; the tools
appear only when the browser or the AI app supports WebMCP, and support is still arriving, so check your browser or AI
app's own notes. Without it, use AI assist or [your own AI agent](./ai-agents.md).
