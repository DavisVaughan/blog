---
title: Sent from my iPhone
date: '2026-12-22'
slug: sent-from-my-iphone
---

This entire post was _Sent from my iPhone_.

Including:

- The content
- The videos
- Getting both onto my computer
- Pushing changes to GitHub 
- Reviewing the blog preview
- Merging the pull request 

It looks a little like this:

::: {style="display: flex; justify-content: center;"}
{{< video video/obsidian-and-rex.mp4 width="300" height="652" >}}
:::

I used some neat technology to make this happen, including: 

- [Obsidian](https://obsidian.md/) (including Obsidian Sync and `obsidian-headless`) for editing and syncing back to my computer
- [Rex](https://www.superlogical.com/rex) for accessing a terminal from my phone, in particular for git commands and port forwarding of the site’s preview
- [Quarto](https://quarto.org/) as my blog engine, and in particular `quarto preview` for live previews
- GitHub’s mobile app

[Okay, I cheated a little and did some video editing on my Mac for the sake of time, sue me.]{.aside}

## But why?

I’ve recently been doing more and more “work” related things from my phone. This is mostly due to becoming a father and having to be a bit more flexible with my schedule.

Luckily, one benefit of the AI boom is that “work from ~~home~~ phone” got much more viable. Particularly for coding!

Claude Code and Codex both have mobile apps with remote control features that let you drive real `claude` and `codex` terminal sessions on your computer. 

![](img/codex.png){width=300 fig-align="center"}

Rex makes it incredibly simple to drop into a terminal on your machine (more on this later).

And the GitHub mobile app is surprisingly not complete garbage. In particular, I've had great success with letting an agent open a PR, using GitHub mobile’s diff viewer to add inline comments, and then invoking a `/gh-address-review` skill of mine to let an agent address all of my review comments at once.

But you know what still sucks from mobile? Writing!

## Mobile writing

Here’s my ideal mobile writing experience:

Computer:

- Holds my `blog/` as a folder of Markdown files
- `blog/` is a git repo, connected to GitHub 
- Pushing to GitHub triggers a site rebuild

Mobile:

- WYSIWYG markdown editor
- Can see and edit any file in `blog/`. Edits sync back to my computer in real-time.
- Can commit edits and push to GitHub 
- Bonus points if you can preview the site edits before they go live

For some reason this is…so hard???

But I’ve finally come up with a solution I’m pretty happy with. The rest of this post explains how it works.

## Obsidian

I’m not an Obsidian power user by any means, but I will admit they make a pretty darn good notes app.

In fact, I’d go so far as to say that they make _the best_ WYSIWYG markdown editor for mobile. It just _feeeeeeels_ good, and you can tell they’ve sunk a lot of human effort into making it so.

Just look at this, notice the bold H2 header, the italicized words, the monospaced `blog/`, and the useful toolbar. And it’s all just plain markdown underneath!

![](img/obsidian.png){width=300 fig-align="center"}

So ideally I wanted to write posts from the Obsidian app. But how do I sync these back to `blog/` on my computer?

### Obsidian Sync

[Obsidian Sync](https://obsidian.md/sync) is a paid add on to Obsidian that allows you to sync your notes across any device you open the Obsidian app in.

It’s fairly cheap at $5/month (but also a bit limited, but good enough for me), and the Obsidian devs have done such a good job with their _free_ software that I’m happy to give them a little money for this.

I’ve looked at this before but couldn’t _quite_ figure out how to set this up to work for me. How do I tell Obsidian about `blog/`? How often is it syncing? Is it instant? Do I have to keep the Obsidian app on my Mac open at all times for it to work? These questions left enough blanks in my head that I gave up multiple times.

However, I recently discovered Obsidian’s new [`obsidian-headless`](https://obsidian.md/help/sync/headless) client. With this, I can keep Obsidian closed on my Mac and instead run `ob sync —continuous` and that will aggressively push any changes made to my Obsidian Sync’d folders to files on disk on my Mac.

With that, it finally clicked. Here’s the setup I ended up with on the Obsidian side of things:

On Obsidian mobile, create a remote Vault called `Blog`. Think of a Vault like a Google Drive folder called `Blog` that lives in the cloud on Obsidian’s servers.

On a computer, run the following:

```bash
cd ~/blog/
ob sync-setup —vault “Blog”
```

This links your local `blog/` folder up with the `Blog` cloud folder (vault) on the Obsidian server.

On the first sync, it’ll _push_ any local files (that Obsidian recognizes) up to `Blog` and _pull_ any remote files into `blog/` (merging any conflicts).

After that, run:

```bash
ob sync —continuous
```

And boom! Obsidian will now continuously keep Obsidian mobile and my computer’s `blog/` folder in sync, using the cloud `Blog` vault as the intermediate source of truth.

The image below shows a split Rex terminal. On the left is Obsidian’s continuous syncing. On the right is a Quarto preview, which we’ll talk about in a moment.

![](img/terminal.png)

In summary:

✅ Best in class WYSIWYG mobile markdown editing

✅ Two-way sync between phone and computer

## Rex

The other half of this is what happens when I’ve _finished_ a post. My blog lives [on GitHub](https://github.com/DavisVaughan/blog), and I’ve set up a [GitHub action](https://github.com/DavisVaughan/blog/blob/main/.github/workflows/quarto-publish.yaml) that deploys it on any push to `main`, but how can I perform that push from my phone?

[Rex](https://www.superlogical.com/rex), a new terminal multiplexer (but also so much more) made this incredibly straightforward. Like, so easy that I laughed at how fast I was able to get a Mac terminal on my phone.

Download Rex for both Mac and iPhone, and go through their (incredible and whimsical) setup process. Sign in to their built-in Tailscale support on both mobile and Mac, and that’s pretty much it?

Open Rex on mobile and you can launch a terminal session like this:

![](img/rex.png){width=300 fig-align="center"}

With this, I can push any changes to `blog/` straight to GitHub to kick off a redeploy.

I could have also used Claude Code remote control for this and just asked Claude to commit and push for me from my phone (effectively running Claude in a terminal but with a nice mobile UI), but that lacks one very fun feature, _automatic port forwarding_.

Wouldn’t it be great if I could preview my blog changes on my phone before deploying “for real”? Quarto supports this with `quarto preview`, which runs a live reloading preview of your site on `localhost`, but how to get that on mobile?

Surely I can’t just click the `localhost` url that `quarto preview` spits out on my phone…right?

::: {style="display: flex; justify-content: center;"}
{{< video video/rex-port-forward.mp4 width="300" height="652" >}}
:::

WHAT?

Turns out that Rex will _automatically_ port forward any `localhost` urls you click on through to your current device. So even though “localhost” is really my Mac, I can still open this on my phone.

This is the best kind of magic at work.

In summary:

✅ Terminal access from mobile

✅ Live preview from mobile 

## Caffeinate

There’s one last thing to discuss about this setup. All of this really only works if my Mac is also _on_.

Like, if I’m upstairs on my phone, my Mac needs to be “awake enough” to support Obsidian Sync and Rex connections.

Luckily, Macs ship with a native CLI tool for this, `caffeinate`. Caffeinate keeps your Mac from going to “sleep” (for various different specific meanings of the word).

So when I want to work like this, I run `caffeinate -ims` in a terminal and just leave it.

Hilariously, Rex of course lets me track this terminal from my phone too. So if I decide I’d like to let my computer sleep, I can just close that terminal from Rex.

## A Rex feature request

Rex recently (like yesterday) launched non-terminal blocks with a demo [on YouTube](https://www.youtube.com/watch?v=0alUVbKHQbw). Once GUI blocks are allowed, I bet someone out there could create a killer WYSIWYG markdown editor directly within a Rex block. That would take Obsidian completely out of the picture since I'd be editing through a peer-to-peer connection straight to my Mac. Now _that_ would be cool!