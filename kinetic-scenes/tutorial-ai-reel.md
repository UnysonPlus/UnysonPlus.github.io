---
sidebar_position: 2.43
title: "Tutorial: a 30-second reel from one message"
description: Send ChatGPT, Gemini or Claude one message with a link, and get a finished 30-second reel in Kinetic Scenes. A real example from start to finish, with the message, the answer, a change, your own photos and the video.
keywords: [chatgpt reel tutorial, make a reel with ai, gemini reel, ai video prompt, chatgpt video prompt example, reel for small business]
---

# Tutorial: a 30-second reel from one message

You send your AI one message. It reads how Kinetic Scenes works and writes the video. You paste its answer, add your
photos, and you have a reel. This is a real run for a made-up bakery, Little Oven. This is where we end up:

<img src="/img/kinetic-scenes/tutorial-reel-2.png" alt="Seven frames of the finished reel: a question, 7am, a country loaf photo, the three best sellers, a cinnamon buns photo, Gone by 11, and the bakery's name with its hours" width="1150" />

**You need** a computer, and an AI chat that can open web pages. Kinetic Scenes is free; your AI runs on its own plan.

## 1. Send your AI this message

Copy it and change the details to yours:

```text
Read docs.unysonplus.com/kinetic-scenes/for-ai and make me a 30-second reel about my
bakery.

The name is Little Oven. We bake sourdough every morning, and we sell out by 11 most
days. Our three best sellers are the country loaf, the olive loaf and the cinnamon
buns. Open Tuesday to Sunday, 7 to 1. Our handle is @littleoven. Use warm colours.
```

The first line does the work: it sends the AI to [the page written for AIs](./for-ai.md). The rest is what the video can
say, so give it:

- **The name**, and what you do.
- **One thing that makes people care.** Here: it sells out by 11.
- **Two or three real details**: products, prices, a rating.
- **What people should do next**: your hours, address, website or handle.
- **The look**, if you have one: "warm colours", or your exact colour such as `#00B295`.

Leave out what you don't want on screen. The AI is told not to make anything up, so it can only use what you write.

## 2. Copy its answer, or download its file

The answer has a block of JSON, the format Kinetic Scenes opens. You don't need to understand it. This is the block we
got:

```json
{
  "title": "Little Oven — sold out by 11",
  "format": "9x16",
  "brand": { "bg": "#2A1810", "fg": "#F6ECD9", "accent": "#E2873C", "font": "Fraunces", "transition": "fade" },
  "beats": [
    { "kind": "headline", "text": "Gone by *eleven*", "sub": "Most days we've sold out before lunch", "seconds": 4 },
    { "kind": "proof", "text": "7am", "sub": "Fresh sourdough, out of the oven every morning", "seconds": 3.5 },
    { "kind": "headline", "text": "Worth an *early* alarm", "seconds": 3.5 },
    { "kind": "list", "text": "The ones to beat", "items": ["Country loaf", "Olive loaf", "Cinnamon buns"], "seconds": 6 },
    { "kind": "proof", "text": "Tue–Sun", "sub": "We're open 7 to 1", "seconds": 3.5 },
    { "kind": "headline", "text": "Come while it's still *warm*", "seconds": 3.5 },
    { "kind": "close", "text": "Little Oven", "lines": ["Open Tue–Sun, 7–1", "@littleoven"], "seconds": 4.5 }
  ]
}
```

Copy the **whole answer**. The sentences around the block do no harm. Some AIs (ChatGPT often does) give you a **`.json`
file** to download instead. That works too: download it.

## 3. Add it to Kinetic Scenes

1. Open [Kinetic Scenes](https://kinetic-scenes.unysonplus.com/). If a welcome video shows, click **Start making**.
2. In the start box, choose **An answer from ChatGPT or Gemini**.
3. Skip step 1 there (it is for people without the message above). Go to **2. Add its answer**.
4. Paste the answer and click **Open it**. With a file, click **Upload its .json file** instead (or drop the file there):
   it opens by itself.

The reel plays:

<img src="/img/kinetic-scenes/tutorial-reel-1.png" alt="Six frames of the first version: Gone by eleven, 7am, Worth an early alarm, the list of best sellers, Tue to Sun, and the bakery's name" width="985" />

The AI chose the words, the order and the colours. Kinetic Scenes did the layout, the sizes, the moving shapes and the
animation.

## 4. Ask for a change

Go back to the **same chat** and say what you want in your own words. We sent:

```text
I like it. Two changes: make the first line a question, and add my photos. I have
country-loaf.jpg and cinnamon-buns.jpg.
```

Give the **file names** of your photos. You don't upload them to the AI; it only needs to know what to call them.

<details>
<summary>The answer we got</summary>

```json
{
  "title": "Little Oven — sold out by 11",
  "format": "9x16",
  "brand": { "bg": "#2A1810", "fg": "#F6ECD9", "accent": "#E2873C", "font": "Fraunces", "transition": "fade" },
  "beats": [
    { "kind": "headline", "text": "Awake before *your* alarm?", "sub": "So are we — the oven's already on", "seconds": 4 },
    { "kind": "proof", "text": "7am", "sub": "Fresh sourdough, out of the oven every morning", "seconds": 3.5 },
    { "kind": "photo", "image": "country-loaf.jpg", "text": "The *country* loaf", "seconds": 3.5 },
    { "kind": "list", "text": "The ones to beat", "items": ["Country loaf", "Olive loaf", "Cinnamon buns"], "seconds": 6 },
    { "kind": "photo", "image": "cinnamon-buns.jpg", "text": "Still *warm* cinnamon buns", "seconds": 3.5 },
    { "kind": "proof", "text": "Gone by 11", "sub": "Open Tue–Sun, 7 to 1", "seconds": 3.5 },
    { "kind": "close", "text": "Little Oven", "lines": ["Open Tue–Sun, 7–1", "@littleoven"], "seconds": 4.5 }
  ]
}
```

</details>

## 5. Add your photos

In Kinetic Scenes choose **File › From ChatGPT or Gemini…** and add the new answer. The AI used two file names, so the
app asks for those pictures:

<img src="/img/kinetic-scenes/chat-ai-pictures.png" alt="The answer, added as a file, with a third step, Add your pictures: country-loaf.jpg and cinnamon-buns.jpg, each with its picture and a Change button" width="656" />

Click **Choose** beside each one. You can also select all your photos at once: they find their places by name. Then click
**Open it**. The photos stay in your browser: they are not sent anywhere.

## 6. Finish it

- **Change a word:** click it on the video and type in the **Inspector** on the right.
- **Add music:** open the **Sounds** tab on the left.
- **Save the video:** click **Export**. In Chrome it needs nothing installed. Other browsers need the
  free AI Dev Kit: see [Export](./export.md#video).

Do your own edits last. Pasting a new answer opens a new scene without them (**Undo** brings the old one back).

## More messages to try

```text
Read docs.unysonplus.com/kinetic-scenes/for-ai and make me a 20-second reel for our
sale. The shop is …, everything is 30% off until Sunday, and the code is …
```

```text
Read docs.unysonplus.com/kinetic-scenes/for-ai and make me a 45-second YouTube video
(16x9) with five tips for …. The tips are: 1. … 2. …
```

```text
Read docs.unysonplus.com/kinetic-scenes/for-ai and make me a square video that
announces our event: …, on … at …. Tickets are at …
```

## If something goes wrong

| What happens | What to do |
|---|---|
| The AI says it cannot open the page | Use the start box instead: it has a **Copy the request** button that holds the whole format. See [Make a video with ChatGPT or Gemini](./chatgpt-and-gemini.md). |
| The AI writes a script or a storyboard, not JSON | Say: *"Answer with the outline as one JSON code block, as that page says."* |
| Kinetic Scenes lists problems | Click **Copy the problems for your AI**, paste that in the chat, and paste the new answer. |
| The video is too long or too short | Say the length you want: *"make it 20 seconds"*. |

*About this example: the answers are Claude's, word for word. We gave it the text of the page together with the message.
The photos are free stock photos from Pixabay.*
