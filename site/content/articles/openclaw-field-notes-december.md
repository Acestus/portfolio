---
title: "OpenClaw Field Notes for December"
date: 2026-11-30
draft: false
tags: ["openclaw", "automation", "jellyfin", "field-report"]
summary: "I set up Jellyfin and Nextcloud, then used OpenClaw to book gym classes by clicking through the Android app."
---

I’ve been continuing to work on OpenClaw. Last week was a slow week, so it gave me time to knock out a few projects using it. I wrote about [my OpenClaw setup back in June](https://acestus.com/articles/june-openclaw-field-report/), and here’s what I’ve been doing with it lately.

I’d been meaning to set up a media server, and that went pretty smoothly. In 90 minutes, I was able to set up Jellyfin with several backups. I also set up a cloud drive called Nextcloud on the Raspberry Pi. Oh, by the way, Jellyfin is running on the Mac Mini.

I have both machines and my phone on Tailscale, so I can watch movies on my phone that live on the SD card attached to the Mac Mini. Same with the files. I can go into the Files app on my phone and get to my Nextcloud files on the Raspberry Pi. And all of that syncs to archive storage in Azure. It’s working out pretty smoothly so far.

I’ve also started trying different automations. I think the hardest ones are where you can’t use a CLI or an API. You just have to rely on ClickOps. I wanted to be able to say, “Hey, sign me up for a gym class on Thursday,” and have OpenClaw take care of it.

I set that up using Playwright and a little Android emulator on the Mac Mini. I installed my gym’s app on it and signed in. Now when I say, “Hey, create this reservation” or “Cancel that reservation,” OpenClaw orchestrates the whole thing. The automation clicks through the menus, presses the buttons, and uses acceptance tests to check what happened before reporting back. That was the hardest one, where it actually had to go in and press the buttons, and it worked out really well.

```mermaid
sequenceDiagram
  accTitle: How OpenClaw handles a gym reservation
  participant U as Me
  participant O as OpenClaw
  participant P as Playwright
  participant G as Gym app
  U->>O: Book or cancel a class
  O->>P: Run the automation
  P->>G: Tap through the app on Android
  G-->>P: Show the result
  P-->>O: Return the result
  O->>O: Check with acceptance tests
  O-->>U: Report what happened
```

I also tried my hand at making [a short AI video](https://stvideosprdscus001.z21.web.core.windows.net/videos/happiest02.mp4) to see how well it works for explaining topics.

So that’s kind of what I’ve been doing with OpenClaw lately. I updated my CLI to .NET 11, and I’m adding all these tools and features to it and keeping it all in GitHub. It’s working out great.
