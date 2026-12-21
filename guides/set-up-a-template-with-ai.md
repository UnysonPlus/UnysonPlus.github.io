---
title: "Set up a free WordPress template with your AI app"
sidebar_label: "Set up a template with AI"
description: "Let Claude, Claude Code or Cursor import a free Unyson+ template into WordPress and change it to fit your business. What you need, five setup steps, and what to check at the end."
keywords:
  - set up wordpress template with ai
  - ai wordpress website builder
  - claude wordpress template
  - cursor wordpress template
  - free wordpress templates
---

# Set up a free WordPress template with your AI app

Every template on [templates.unysonplus.com](https://templates.unysonplus.com/) is a finished site. Your AI app can
import it into your WordPress, then replace the sample business with yours: the words, prices, contact details, menu,
footer and form. You copy one prompt from the template's page and answer its questions. The
prompt is on the [Ashby Wren page](https://templates.unysonplus.com/free-real-estate-wordpress-template/#ai) first; the other templates are getting theirs.

This page gets your site ready for that prompt. You do it once per site.

## Before you start

- **A new, empty WordPress site with an `https://` address.** Most web hosts install WordPress in one click. On a new
  site the template brings its own home page, menus, colours, header and footer. If your site already has pages, the
  template's pages come in as drafts and your design stays as it is.
- **WordPress 6.9 or newer.** Update under *Dashboard → Updates* if yours is older.
- **An AI app that can connect to your site**, such as Claude, Claude Code or Cursor. The template, the plugin and the
  theme are free; the AI app has its own plan.
- **Your details:** business name, what you do, phone, email, address, opening hours, what you sell and the prices you
  want to show. A logo and photos help, but you can add them later.

:::note[WordPress on your own computer]
Claude Code, Cursor and other programs on the same computer can work on it. Web apps such as claude.ai cannot, because
they connect from the internet.
:::

## Get your site ready

### 1. Add Unyson+

1. Download [unysonplus.zip](https://github.com/UnysonPlus/UnysonPlus/releases/latest/download/unysonplus.zip) and leave
   it zipped.
2. In WordPress, open *Plugins → Add New → Upload Plugin*, choose the file, then **Install Now** and **Activate**.
3. A notice offers the free theme. Press **Install & activate Unyson+ Theme**.

### 2. Turn on the AI Assistant

Open *Unyson+ → Extensions* and press **Download** next to **AI Assistant**. It takes about half a minute and turns on
the page builder and the form builder too.

### 3. Turn on Template Library

Open *Unyson+ → AI Assistant* and follow **Connect an outside AI app** near the top. Press **Turn on Template Library**.
Do this before you connect your AI app: some apps read the list of tools only once.

### 4. Allow access and check the connection

On the same screen:

1. Choose **Read and write** and press **Save access**.
2. Press **Check the connection**. Fix anything marked ✗. If it says the site uses "Plain" web addresses, press the
   button beside it.

### 5. Connect your AI app

- **Apps with a web sign-in, such as Claude:** add the **Server URL** from this screen as a custom connector. Your site
  opens; choose *Read and write* and press **Allow**. No password is needed.
- **Coding agents, such as Claude Code or Cursor:** press **Create a connection password**, then **Copy everything**, and
  add it to the program.

The exact steps for each program are in
[Connect an AI coding tool to your WordPress site](./connect-ai-tools-to-wordpress.md).

:::caution[Keep the connection password private]
Anyone who has it can change your site as you. Give it only to your own AI app. The template pages never ask for it.
:::

## Run the prompt

1. Open the page of the [template](https://templates.unysonplus.com/) you want and copy its prompt.
2. Paste it into your AI app, with the connection to your site switched on.
3. The AI looks at your site, then asks about your business in one message. **Your answer is the go-ahead**, so read what
   it says it will change first.
4. It imports the template and changes each page. Allow about 15 to 25 minutes.

The prompt tells the AI to use only facts you gave it. When something is missing, it removes that part or writes a plain
sentence, and lists it for you at the end.

## Check the result

AI apps often cannot see your pages, so look yourself:

- Open every page on a computer and on a phone, and click every menu item.
- Look for the sample business's name, logo, people and phone number.
- Read every sentence as a customer would. Is each one true?
- Send yourself a message through the contact form. If it doesn't arrive, set up sending under *Unyson+ → Extensions → Mailer → Settings*.
- Replace the template's photos with your own. The template's photos are free for commercial use, but they don't show your
  work.

When you are done, you can disconnect the AI: press **Revoke** or **Sign out** next to it on the *Outside AI programs*
screen.

## If something goes wrong

| What you see | What to do |
|---|---|
| The AI says it has no Unyson+ tools | Check step 5. In Claude, switch the connector on for that chat. |
| The AI says it cannot import the template | Turn on Template Library (step 3), then disconnect and connect the AI app again. |
| Every page except the home page says "Page not found" | Open *Settings → Permalinks*, choose **Post name** and press **Save Changes**. |
| An extension fails to download | GitHub limits downloads from one server. Wait an hour and try again. |
| You don't like the result | Ask the AI to undo the import. It removes the pages, menus and photos it added and puts your settings back. Pages edited since then go to the Trash. |

## Without AI

You can also import a template by hand: download its .zip, open *Unyson+ → Template Library → Starter Sites*, choose the
file and press **Import**. See [Starter Sites](/extensions/template-library/starter-sites).
