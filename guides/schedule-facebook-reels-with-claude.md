---
title: "How to upload and schedule Facebook, Instagram and Threads Reels with Claude (free, with Meta's own API)"
sidebar_label: "Schedule Facebook Reels with Claude"
description: "Let Claude upload and schedule Reels on your Facebook Page with Meta's own API: no third-party posting service. A step-by-step setup of the Meta app, its permissions and the token, the three calls that publish a reel, and the mistakes we made on the way."
keywords:
  - schedule facebook reels with ai
  - upload facebook reels api
  - facebook reels api
  - automate facebook reels
  - claude code facebook
  - meta graph api reels
  - schedule reels free
  - facebook page video api
  - instagram reels api
  - threads api video post
  - post instagram reels with ai
  - bluesky api video post
---

# How to upload and schedule Facebook Reels with Claude

A reel that is already made still needs uploading to every place you post: YouTube, then Facebook, then the rest. This
guide sets up the Facebook part so that Claude does it from one message:

> *"Upload the reel in my upload folder to my Facebook Page, scheduled for the same time it goes live on YouTube."*

It uses **Meta's own API**, with an app that belongs to you. No posting service sits in the middle holding the keys to
your Page. It is free, and it took us about half an hour, most of it in Meta's set-up screens. We wrote this down the
day we did it for the Unyson+ Page, with every wrong turn.

This is the companion to [Upload to YouTube with Claude](./upload-youtube-videos-with-claude.md).

:::note[Instagram and Threads]
The same Meta app also posts to Instagram: see [Instagram reels with the same app](#instagram-reels-with-the-same-app)
and [Threads](#threads-with-the-same-app) below. [Bluesky](#bluesky-no-app-to-create) has its own, simpler way in.
This page only describes steps we have run ourselves.
:::

## What you get

| Claude can | Not through this route |
|---|---|
| Upload a reel straight from a file on your computer | Post to a personal profile (Pages only) |
| Publish it now, or schedule it from 10 minutes to 29 days ahead | Schedule further ahead than 29 days |
| Set the title and the caption | |
| Read back whether it is processed, scheduled or live | |

**Meta's rules for a reel:** vertical (9:16), 1080 x 1920 recommended and 540 x 960 at least, 3 to 90 seconds, 24 to
60 frames a second, MP4. A Page can publish 30 reels through the API in any 24 hours.

## What you need

- A **Facebook Page** you manage (you need the right to create content on it).
- A free **Meta developer account**: sign in at [developers.facebook.com](https://developers.facebook.com) with the
  Facebook account that manages the Page.
- **Claude Code**, or another AI tool that can run commands on your computer.

## Step 1: Create the Meta app

Go to **My Apps › Create App**, give it a name and your email, and you reach **Use cases**.

**Tick only what you will use.** For Facebook alone that is **Manage everything on your Page**. We also ticked the
Instagram and Threads use cases, because we want those next:

<img src="/img/guides/meta-reels-use-cases.png" alt="Meta's Create an app screen, Use cases step, with three ticked: Access the Threads API, Manage messaging and content on Instagram, and Manage everything on your Page" width="508" />

:::warning[Do not tick everything]
Our first try had eight use cases ticked, including ads and WhatsApp. Each one adds permissions the app does not
need, and some add requirements later (WhatsApp says "Business portfolio required" on the tile itself). Fewer use
cases means an app with nothing to verify: ours came out with "No requirements identified".
:::

On the **Business** step, choose **I don't want to connect a business portfolio yet**. A portfolio is for apps that
handle other businesses' data, and this one only posts to your own Page.

<img src="/img/guides/meta-reels-business.png" alt="The Business step: the option I don't want to connect a business portfolio yet" width="510" />

The **Overview** should show your use cases, no business, and no requirements. Click **Create app**.

<img src="/img/guides/meta-reels-overview.png" alt="The Overview step: the app name and email, the use cases, No business selected, and No requirements for the use cases on this app" width="510" />

## Step 2: Add the permissions

The app's dashboard lists one row per use case:

<img src="/img/guides/meta-reels-dashboard.png" alt="The app dashboard with rows to customise the Threads, Page and Instagram use cases" width="880" />

Open **Customize the Manage everything on your Page use case** and add these three permissions:

- `pages_show_list`
- `pages_read_engagement`
- `pages_manage_posts`

## Step 3: Get an access token

1. Open **Tools › Graph API Explorer**.
2. Set **Meta App** to your app, and **User or Page** to **Get User Access Token**.
3. Add the three permissions from step 2.
4. Click **Generate Access Token**. A Facebook window opens: choose your Page and approve.

<img src="/img/guides/meta-reels-token.png" alt="The Graph API Explorer: the Access Token box, Generate Access Token, the app chosen under Meta App, User Token, and the list of permissions" width="196" />

You also need the app's **App ID** and **App secret**, from **App settings › Basic** (click **Show** for the secret).

:::warning[Keep these three out of chats and repositories]
The token and the app secret control your Page. Save them in a private file on your computer and have Claude read
them from there. If you use an AI browser assistant to click through Meta's screens, let it navigate and copy the
secrets yourself: ours declined to handle them, which is the right instinct.
:::

## Step 4: Make the token last, and find your Page

The token from the Explorer is short-lived (an hour or two). Ask Claude to do two things with it:

> *"Exchange my Meta token for a long-lived one, then list my Pages with their ids."*

Behind that are two calls. The first swaps the short token for one that lasted **60 days** in our set-up:

```text
GET https://graph.facebook.com/v27.0/oauth/access_token
    ?grant_type=fb_exchange_token&client_id=APP_ID&client_secret=APP_SECRET&fb_exchange_token=SHORT_TOKEN
```

The second lists every Page the token can reach, each with **its own Page token**, which is the one that publishes:

```text
GET https://graph.facebook.com/v27.0/me/accounts?fields=id,name,access_token,tasks&access_token=LONG_TOKEN
```

Check that the Page you want is in the list and that its `tasks` include `CREATE_CONTENT`.

## Step 5: Upload and schedule a reel

A reel goes up in three calls. Claude runs them; this is what they are.

**1. Start.** Ask for an upload slot:

```text
POST https://graph.facebook.com/v27.0/PAGE_ID/video_reels
     upload_phase=start, access_token=PAGE_TOKEN
```

The answer has a `video_id` and an `upload_url`.

**2. Upload the file** to that address, as the raw bytes of the MP4, with these headers:

```text
POST {upload_url}
Authorization: OAuth PAGE_TOKEN
offset: 0
file_size: <the file's size in bytes>
```

**3. Finish**, and say when it should go out:

```text
POST https://graph.facebook.com/v27.0/PAGE_ID/video_reels
     upload_phase=finish, video_id=VIDEO_ID, access_token=PAGE_TOKEN,
     title=<the title>, description=<the caption>,
     video_state=SCHEDULED, scheduled_publish_time=<Unix time, 10 minutes to 29 days ahead>
```

Use `video_state=PUBLISHED` with no time to publish at once.

Here is the whole thing as a short Python script, with nothing beyond the standard library:

```python
import json, os, urllib.request, urllib.parse

G = 'https://graph.facebook.com/v27.0/'

def call(url, data=None, headers=None):
    req = urllib.request.Request(url, data=data, headers=headers or {}, method='POST')
    return json.load(urllib.request.urlopen(req, timeout=600))

def upload_reel(page_id, page_token, video, title, caption, publish_at=None):
    start = call(G + page_id + '/video_reels',
                 urllib.parse.urlencode({'upload_phase': 'start', 'access_token': page_token}).encode())
    video_id = start['video_id']
    call(start['upload_url'], open(video, 'rb').read(),
         {'Authorization': 'OAuth ' + page_token, 'offset': '0', 'file_size': str(os.path.getsize(video))})
    finish = {'upload_phase': 'finish', 'video_id': video_id, 'access_token': page_token,
              'title': title, 'description': caption,
              'video_state': 'SCHEDULED' if publish_at else 'PUBLISHED'}
    if publish_at:
        finish['scheduled_publish_time'] = str(publish_at)   # Unix time
    call(G + page_id + '/video_reels', urllib.parse.urlencode(finish).encode())
    return video_id
```

## Step 6: Check what Facebook has

Ask Claude to read the reel back instead of trusting the upload:

```text
GET https://graph.facebook.com/v27.0/VIDEO_ID
    ?fields=status,published,scheduled_publish_time,title,length,permalink_url&access_token=PAGE_TOKEN
```

Ours came back as processed, 48 seconds long, `published: false`, with the scheduled time we asked for and its
future address. You can also see and edit the reel in **Meta Business Suite**, under scheduled content.

## Instagram reels with the same app

The same app and the same token post reels to Instagram. Two things have to be true first, and neither is obvious.

**1. The Instagram account must be a professional account.** In Instagram, open **Settings › Profile type and tools
› Switch to professional account** and choose **Business** (Creator also works). Having an account is not enough: a
personal account cannot be posted to through the API.

**2. It must be connected to your Facebook Page.** On Facebook, switch into the Page, then open **Settings & privacy
› Settings › Linked accounts › Instagram › Connect account**. Facebook confirms with "Instagram connected".

Add two more permissions in the app's Instagram use case and in the Graph API Explorer: `instagram_basic` and
`instagram_content_publish`. If your token was made with them already, you do not need a new one after linking: ours
kept working.

Ask Claude to confirm the link before anything else:

```text
GET https://graph.facebook.com/v27.0/PAGE_ID?fields=instagram_business_account{id,username}&access_token=PAGE_TOKEN
```

That returns the Instagram account's id, which every call below uses. An empty answer means step 1 or 2 is not done.

### Upload, then publish

A reel is posted in two halves. The first is private; the second makes it public.

**Upload.** Create a container, send the file to the address it gives back, and wait until Instagram has processed it:

```text
POST https://graph.facebook.com/v27.0/IG_ID/media
     media_type=REELS, upload_type=resumable, caption=<the caption>, thumb_offset=<cover frame, in milliseconds>,
     access_token=PAGE_TOKEN
     → { "id": CONTAINER_ID, "uri": "https://rupload.facebook.com/ig-api-upload/..." }

POST {uri}        (the raw bytes of the MP4)
Authorization: OAuth PAGE_TOKEN
offset: 0
file_size: <the file's size in bytes>

GET https://graph.facebook.com/v27.0/CONTAINER_ID?fields=status_code&access_token=PAGE_TOKEN
     → repeat every few seconds until status_code is FINISHED
```

**Publish.** One call, and the reel is public at once:

```text
POST https://graph.facebook.com/v27.0/IG_ID/media_publish
     creation_id=CONTAINER_ID, access_token=PAGE_TOKEN
```

### What is different from Facebook

| | Facebook Page | Instagram |
|---|---|---|
| Scheduling | Yes, 10 minutes to 29 days ahead | **None in the API.** The reel goes public when you publish |
| Title | A title and a caption | A caption only |
| Cover | Set afterwards | `thumb_offset`: the frame at that many milliseconds |
| Daily limit | 30 reels | 100 posts |

Because Instagram cannot schedule, there are two ways to time a reel: publish it when you are ready, or have a
scheduled task on your computer run the publish call at the chosen time (the computer must be on). An uploaded
container that is not published is kept for 24 hours.

Our first reel went out this way, and we opened it in a browser that was not signed in: it was public, with its
caption, even though the app is still marked "Unpublished".

## Threads with the same app

Threads uses the same Meta app but its own sign-in, and it is the quickest of the three to connect.

1. In the app dashboard, open **App roles › Roles › Add People**, choose **Threads Tester** and type your Threads
   username. The role shows as **Pending**.
2. In Threads, open **Settings › Account › Website permissions › Invites** and accept the invitation.
3. Back in the dashboard, open **Use cases › Access the Threads API › Customize › Settings**. Under **User Token
   Generator**, click **Generate Access Token** beside your profile and approve. The token it shows already lasts 60
   days. You do not need a redirect address for this.

To extend the token later (once it is at least a day old):

```text
GET https://graph.threads.net/refresh_access_token?grant_type=th_refresh_token&access_token=TOKEN
```

### Threads fetches the video itself

Threads does not accept a file. You give it a public address and it downloads the video from there:

```text
POST https://graph.threads.net/v1.0/THREADS_USER_ID/threads
     media_type=VIDEO, video_url=<a public https address of the MP4>, text=<up to 500 characters>, access_token=TOKEN
     → { "id": CONTAINER_ID }

GET https://graph.threads.net/v1.0/CONTAINER_ID?fields=status,error_message&access_token=TOKEN
     → repeat every few seconds until status is FINISHED

POST https://graph.threads.net/v1.0/THREADS_USER_ID/threads_publish
     creation_id=CONTAINER_ID, access_token=TOKEN
```

We put the reel in our WordPress media library for a minute (one call to the site's REST API,
`POST /wp-json/wp/v2/media`, with an application password), hand that address to Threads, and delete the file as soon
as the status is FINISHED: Threads has its own copy by then. Any public address works.

Like Instagram, Threads has **no scheduling**, so the same scheduled task on our computer publishes each reel at its
time. The limit is 250 posts a day, and a video can be up to five minutes long.

## Bluesky: no app to create

Bluesky is not part of Meta, and it is the simplest of them all: there is no app to register, no permissions to ask
for and no review. Claude signs in with your handle and an **app password**.

1. **Confirm your email address** in Bluesky, under **Settings › Account**. Bluesky refuses videos until you do.
2. Open **Settings › Privacy and security › App passwords** and create one. Use it instead of your normal password:
   you can cancel it at any time without changing your login.
3. Save your handle and the app password in a private file on your computer, and tell Claude where the file is.

Then ask:

> *"Post this reel to my Bluesky account. My sign-in is in that file; don't print it."*

### The calls behind it

**1. Sign in.** The answer has your account's id (`did`), a token (`accessJwt`), the address of the server that holds
your account (in `didDoc`) and `emailConfirmed`:

```text
POST https://bsky.social/xrpc/com.atproto.server.createSession
     { "identifier": "you.bsky.social", "password": "APP_PASSWORD" }
```

**2. Get a short-lived token for the upload.** `YOUR_SERVER` is the server address from step 1, and `aud` is the same
server's name with `did:web:` in front:

```text
GET https://YOUR_SERVER/xrpc/com.atproto.server.getServiceAuth
    ?aud=did:web:YOUR_SERVER&lxm=com.atproto.repo.uploadBlob&exp=<Unix time, up to 30 minutes ahead>
Authorization: Bearer ACCESS_JWT
```

**3. Send the file** to Bluesky's video service, and wait until the job returns a `blob`:

```text
POST https://video.bsky.app/xrpc/app.bsky.video.uploadVideo?did=YOUR_DID&name=reel.mp4
Authorization: Bearer UPLOAD_TOKEN
Content-Type: video/mp4
(the raw bytes of the MP4)

GET https://video.bsky.app/xrpc/app.bsky.video.getJobStatus?jobId=JOB_ID
     → repeat every few seconds until the answer has a "blob"
```

**4. Post it.** Nothing is public until this call:

```text
POST https://YOUR_SERVER/xrpc/com.atproto.repo.createRecord
Authorization: Bearer ACCESS_JWT
     { "repo": "YOUR_DID", "collection": "app.bsky.feed.post", "record": {
         "$type": "app.bsky.feed.post", "text": "...", "createdAt": "2026-12-17T12:37:45.000Z",
         "facets": [ ... ],
         "embed": { "$type": "app.bsky.embed.video", "video": <the blob>,
                    "alt": "...", "aspectRatio": { "width": 1080, "height": 1920 } } } }
```

### What to know

- **The text limit is 300 characters**, shorter than the other platforms, so have Claude write a short version.
- **Hashtags and links are not clickable by themselves.** Each one needs a `facet` giving where it starts and ends,
  counted in **bytes**, not characters: an emoji or an accented letter before it shifts the count.
- **A video can be up to 100 MB and three minutes long.**
- **There is no scheduling**, so the scheduled task on our computer posts each reel at its time, as it does for
  Instagram and Threads.
- **Give the post its own key** (`rkey` in the last call) and save it first. If the answer gets lost, Claude can look
  that key up instead of posting the reel twice.

Our first reel, an 18 MB file, took under a minute to upload and process. We opened the post without signing in, and
the video played, with its text and clickable hashtags.

### Scheduled text and picture posts

The same scheduled task can publish ordinary posts, not only reels. Ask Claude to keep a small queue file: each post has
its time, its text and up to four pictures, and the task publishes it once the time has passed. You then just say what you
want: *"Post this on Bluesky on Sunday at 8 in the evening, with this screenshot."*

A picture is sent before the post, and the post points to it:

```text
POST https://YOUR_SERVER/xrpc/com.atproto.repo.uploadBlob
Authorization: Bearer ACCESS_JWT
Content-Type: image/jpeg

     <the picture file>
```

The answer holds a `blob`. Put it in the post's `embed`:

```text
"embed": { "$type": "app.bsky.embed.images", "images": [
    { "image": <the blob>, "alt": "What the picture shows",
      "aspectRatio": { "width": 2000, "height": 1333 } } ] }
```

Ask Claude to build these in:

- **Shrink each picture to under 1 MB**, and save the smaller copy with the queue. Then moving or deleting
  the original does no harm.
- **Save the copy without its hidden data.** A phone photo can carry the place where it was taken.
- **Require a description (`alt`) for every picture**, for people who use a screen reader.
- **Always write the time zone with the time.** A time without one can be hours wrong.
- **Make the post's key when it is queued.** Bluesky refuses the same key twice, so a failed try can safely be repeated.

The computer still has to be on at that time. Ours tries again every ten minutes and gives up after twelve hours.

## One schedule for every platform

We treat YouTube as the master schedule. A small script reads the publish date of every private video on the channel,
then:

- schedules the same reel on the Facebook Page for the same moment (Facebook can schedule);
- every ten minutes, checks whether a reel's time has come and publishes it on Instagram, Threads and Bluesky (they cannot).

It keeps one small file that records which reel went where, so nothing is ever posted twice, and it skips a reel that
is more than twelve hours late (the computer was off) instead of posting it at the wrong time. If you already
scheduled reels on your Page by hand, their time can be changed in place:
`POST /{post-id}` with a new `scheduled_publish_time` worked for us on posts made in Meta Business Suite.

## The mistakes we made, so you do not have to

| What happened | Why | What to do |
|---|---|---|
| Eight use cases ticked on the first try | It looked safer to add everything | Tick only the use cases you will use; add more later with **Add use cases** |
| **"Error validating client secret"** | The app secret had been copied while still hidden: ten characters instead of thirty-two | Click **Show** first; the real secret is 32 characters |
| Two Pages with almost the same name | An old duplicate Page | Ask for each Page's `username` and pick the one with your address, by id |
| The token reached every Page we manage | We approved all of them in the Facebook window | Fine, but tell Claude the one Page id to post to, and keep it in the script |
| No Instagram account showed up | None was linked to the Page | Link a Business or Creator Instagram account to the Page, then make a new token |
| The scheduled time came back in a different format | Sent as a Unix number, returned as a date and time | Compare the moment, not the text |
| The site answered a 50 MB upload with a memory error | The file was saved, but WordPress ran out of memory building its reply | Send Threads a lighter copy (we re-encode anything over 25 MB) and check the media library for a leftover |
| Bluesky refused the video with `unconfirmed_email` | The account's email address had not been confirmed; signing in worked all the same | Confirm it under **Settings › Account**, then send the video again |
| The first Instagram upload failed with no message | Unknown: the same call worked a minute later | Try once more before changing anything, and have the script print the full error |

## Limits, and one thing we have not confirmed

- **Pages only**, 30 reels a day, 3 to 90 seconds, vertical.
- **Scheduling reaches 29 days ahead**, and no closer than 10 minutes.
- **The long-lived token lasted 60 days for us.** When a call starts failing with an expired token, make a new one in
  the Graph API Explorer (step 3).
- **An unpublished app can still post publicly, on Instagram at least.** Our app is marked "Unpublished", and the
  Instagram reel it posted was visible to a signed-out visitor. Our first Facebook reel is still scheduled, not live,
  so the same is not confirmed for a Page yet: check your own first reel while signed out.

## Where the reels come from

We make ours in [Kinetic Scenes](/kinetic-scenes), the free motion-graphics studio that is part of Unyson+: Claude
builds the reel, we preview and export it, and the same session uploads it to YouTube and Facebook with its title
and caption.
