---
title: "Year of the Linux Desktop!"
draft: false
slug: "year-of-the-linux-desktop"
date: 2026-12-29
categories: 
  - "Linux"
  - "Computing"
  - "Technology"
  - "Freedom"
---

## TLDR

Several months ago I finally did it. I switched my main desktop from Windows 11 to Linux; specifically, Bazzite. Why? How? Did it hurt? Read on!

## What is an Operating System?

An operating system is the most crucial component of a computer's software stack, that brokers communication between software and hardware. It acts as the intermediary between applications, programs, and user commands, and the hardware the computer is running on. It manages scheduling CPU time and memory, as well as abstracting numerous other components of a system in a way that may be consumed more easily by software installed. There have been hundreds of different operating systems in the last 50 years, but the biggest names in the space are Windows, macOS, Unix, and Linux.

It is likely that you already know of macOS and Windows; they are by far the most recognizable operating systems around. You've likely seen Linux in one flavor or another, and you may even be using a Linux-based OS now and not even realize it. Generally any movie with a hacker in it will showcase something like Linux... The famous "It's a Unix system" line from Jurassic Park comes to mind; TRON:Legacy and (of course) the Matrix series as well. The Android OS is based on Linux. Numerous wearables, smart devices, and other gadgets, are running Linux. [Linux powers much of the internet’s server infrastructure.](https://fosspost.org/linux-server-market-share-statistics/!)

Linux isn't new, and it isn't small. But before I explain why I chose it for my desktop, it helps to share the range of operating systems I've used.

## My history with Operating Systems

My first computer was an Apple IIe. My grandfather had an IBM PC running Windows 3.1, which I often got to use. At home, we later upgraded to a Macintosh Performa 6360 running System 7.5, then to an eMachines PC running Windows ME (we shall not discuss this...). Years later, I built my first PC and ran Windows XP.

Windows wasn't my only experience. In college, I experimented with Yellow Dog Linux on the PS3 and wrote Java programs for my courses. I also used Mac OS X on a 12-inch 2004 PowerBook G4. I tried a range of Linux distributions, built Beowulf clusters, hosted private game servers, and helped build and maintain resources for the college radio station.

When I started graduate school, I upgraded to a 17-inch MacBook Pro. While working at the university, I used both Mac OS X and Windows, and maintained Linux and AIX systems professionally until I changed jobs in 2018. At home, I’ve run Linux on my NAS and server cluster for about 15 years.

My perspective on desktop operating systems doesn't come from Windows alone: I've used Windows, Mac OS, and Linux firsthand, and worked with Linux and AIX professionally. Still, Windows remained the OS on my main PC for years.

## Why leave Windows?

[OS market share data for desktops](https://gs.statcounter.com/os-market-share/desktop/worldwide/) puts Windows OS usage at ~63%, macOS at ~15%, OS X (Apple's OS line before macOS) at ~12%, and Linux at ~9%.

Nine percent is not a lot of percent... Why leave Windows to go to an OS family with such a low userbase? Windows was *the* OS for a very long time. Early Windows versions brought a graphical interface to the masses in a way that popularized graphical computing and laid the foundation for the next 30 years of the platform. Windows 95 modernized the OS and set it apart from the copy-cats. Windows XP refined the experience for the new millennium (we don't talk about ME). Windows 7 was a pleasant refresh. Windows 10 recreated and further defined the new era. It wasn't all success. Windows ME (even though we weren't supposed to talk about it!!!), Vista, and 8 drew heavy criticism, and and many users either skipped or quickly moved on. Even still, Windows is the most used desktop OS, and has been for a while. It is the OS for business. It is the OS with the most software. It is the OS for gaming. And, up until recently, it was the OS I ran on my computers. 

Why leave Windows? I installed Windows 11 almost as soon as it was released. Microsoft made a pretty good decision to make a free upgrade for all Windows 10 users. But there was a catch. There were increased requirements that restricted older (perfectly operational) hardware. Windows 11 (and also Windows 10) enabled significant telemetry collection by default. In some cases advertisements would display within my Start Menu. I saw worse gaming performance than I had on Windows 10. Forced Copilot. RAM usage was high in the early days. Updates are... Well, sometimes they aren't great. But most notably and recently for me, [Recall](https://support.microsoft.com/en-us/windows/ai/ai-features/retrace-your-steps-with-recall); a 'feature' that takes a screenshot of your desktop on a timer, processes it with AI, stores the result in a searchable database, and... Yeah... You get it...

What are we to do? If you want to have a quality experience you MUST USE WINDOWS! Right?!

## Solve for X

Some of you may remember a post I wrote on the (now ~~dead~~ resurrected!) Experience Points blog about Steam OS, Valve's gaming focused Arch-based Linux OS running their Steam Deck and now Steam Machine. ~~As of *this* writing I have yet to ressurect that blog, but~~ the heart of [the article]({{< relref "/exppoints/steam-deck-steamos-3-the-promised-land.md" >}}) was a question; is Steam OS the catalyst to a post-Windows world? I wrote that article prior to owning a Steam Deck, but now that I have had one for over four years I can confidently say that, for me, the answer is a resounding yes. I still haven't written a retrospective article on my experiences with mobile gaming pre and post Steam Deck, but man... That device! And more than the device; Proton, the compatibility layer that allows software intended for Windows to function on Linux, has made "all the difference in the world!" 

Software is the primary component that matters! For a while now, Linux has had the bare necessities to function as a desktop OS. And, it isn't barren regarding offerings! Linux has tons of software available to accomplish the same things you'd want done on Windows or Mac. Even still, there has historically been a lack of software compatibility for the bulk of established and emerging titles. Proton blows that up real quick! Games run well. I have an Nvidia 3090 (RIP EVGA) and am able to play current-gen titles on-release (Control Resonant) without any issues. Older titles run as well, and in several cases run better than when I was using Windows. There is a caveat; kernel-level anticheat is not compatible. Games like Destiny 2, Fortnite (I shouldn't take so long to write these... [Fortnite on Linux](https://onlineservices.epicgames.com/news/eac-linux-v2-brings-fortnite-to-linux-in-beta)), GTA-Online, and a handful of others don't work, and will get your account banned if you try!

Basic software; covered. Gaming (at least the gaming I care about); covered. But, what about the edge-case software that Proton/Wine can't run? I have a 3D printer, and I create models in Autodesk Fusion. What about that?! Well, AI is filling the gap. I first heard of the [Artcraft suite](https://getartcraft.com/) as open-source tools reverse engineered using AI to mimic functionality of mainstream software. The Adobe suite was the first focus and then the Office suite. Along the way I found [SolidCraft](https://solidcraft.io/), which is available via the ArtCraft Launcher, despite being built and maintained by [Tangency Labs](https://github.com/tangency-labs), instead of [Storytold](https://github.com/storytold). It is a drop in replacement for Autodesk Fusion, and does everything that I need to do with the software. It launches fast and works well enough... Covered!

## Nearly a year

- Almost nine months ago I installed Bazzite Linux on a second partition alongside Windows 11. I transferred all files I would want to access from Windows onto a NAS share. 
- I dual booted daily for a month. 
- I went primarily Bazzite after the first month, switching back to Windows 11 for Fusion work, and to grab files I missed. 
- In October 2026 I deleted the Windows 11 partition.

I have run Linux on all of my computers (except my MacBook) for nearly a year.

## Wrap up

Some of my technical friends have been running Linux for years, and this post may seem silly to them. Some of my friends and family exclusively run Windows or Mac, and will never switch. I’ve used macOS, Linux, and Windows at different points in my life. Moving forward; two out of three ain't bad.

Thanks for reading.