---
slug: studio-opens-what-chat-ais-write
title: Why Kinetic Scenes opens the short outline that chat AIs write
authors: [jon]
tags: [kinetic-scenes, ai-assistant, architecture]
date: 2026-12-16
description: A chat AI wrote a video in the short "beats" format from our docs, and the Studio refused it. Instead of asking every AI to write whole scene files, the Studio now opens the short outline, and one docs page written for AIs explains it.
---

**The question:** ChatGPT was asked for a one-minute reel and gave a JSON file, but Kinetic Scenes would not open it. How
can ChatGPT, Gemini or any other AI make videos for the app? Should we point them to the docs so they know how to write it?

<!-- truncate -->

**Context.** The file was correct: it used the short "beats" format from our own docs. Only the AI Dev Kit's command line
could build that format. The Studio opened whole scene files only, and did not say why it refused the other one.

**Options considered.**

- **Docs only: teach every AI the whole scene file.** Full control, but the file is long, has exact preset names and
  timings, and the AI cannot see the result. Many chats also cannot open web pages.
- **A hosted AI in the app.** Simplest for the person, but it costs money for each video and needs accounts and keys.
- **Open the short outline in the Studio.** The AI writes only the words, the order and the brand colours. The app does
  the layout, sizes, contrast and motion, which is the part a chat AI gets wrong.

**Decision.** The third, with docs for it. The Studio opens an outline anywhere it opens a scene: a file, pasted text (the
whole chat answer is fine) or a link. A copy-ready request in the start box carries the format, so it works in an AI
that cannot open web pages. [For AIs](/kinetic-scenes/for-ai) is the one page to send an AI to; `llms.txt` points to it.
When an answer has mistakes, the app lists them in words the person can paste back.

**Why.** An AI is good at words and structure, and bad at layout it cannot see. Keeping the outline small puts each part
where it is done well. It also costs the person nothing beyond the AI they already use.

The builder is one source file, used by the Studio and by the AI Dev Kit, so both give the same video. Links carry
outlines only, not whole scene files, because a scene file can hold custom code and a link can come from anyone.
