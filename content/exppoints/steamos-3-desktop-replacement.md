---
title: "SteamOS 3: Desktop Replacement?"
slug: "steamos-3-desktop-replacement"
date: 2022-06-25
author: "Matthew Gill"
description: "Testing SteamOS 3 as a desktop daily driver and desktop replacement on non-Steam Deck PC hardware."
categories:
  - "Technology"
  - "Video Games"
tags:
  - "Steam"
  - "Steam Deck"
  - "SteamOS"
  - "Valve"
---

<p>For a while now SteamOS has been available for download on your PC or via a 'Steam Machine'. I don't want to dwell on the 'Steam Machine' misstep, but suffice it to say that it never caught on as a console replacement, or a Windows OS replacement at the time. With the release of the Steam Deck and SteamOS 3, Valve has evolved the viability of an alternative to Windows for gaming and other things. Thanks to the great community surrounding the Steam Deck and SteamOS, and the significant efforts of <a rel="noreferrer noopener" href="https://github.com/theVakhovskeIsTaken" target="_blank">Adam Jafarov</a>, it is now relatively easy to install SteamOS 3 (as it appears on the Steam Deck) on your modern PC. </p>

<p>Before we get to the really quick how-to I want to set some expectations via a quick list:</p>

<ul><li>This OS Experience is not without it's flaws<ul><li>In my experience, the 'Deck' mode was locked to a lower framerate and despite filling my entire 3440x1440 monitor there seemed to be graphical artifacts and cursor placement issues. This was mostly not present in Desktop Mode.</li><li>In Desktop Mode, when adding Non-Steam games to Steam to allow Proton to run the applications, and sometimes when browsing the web in Chromium, I noticed that I intermittently could not click on elements near the middle of the display. I think this is related to having a controller plugged in, but not running a game, as the OS seemed to want to bring up a virtual keyboard for the controller to use. When unplugged, things seemed to run fine.</li><li>SteamOS 3, while recognizing and seemingly using all CPU cores, does not appear to be optimized for non-Steam Deck hardware. Several times while downloading or installing games, I noticed intermittent sluggishness just using the OS. However, the manner in which I installed SteamOS 3 to test could've also been the issue (more below).</li></ul></li><li>Non-Steam Game Libraries are usable, sort of<ul><li>Using the 'Heroic Games Launcher' available via Discover allows the easy installation of games from GOG and Epic; however, mileage will certainly vary on how well the game will run (if at all). The <a rel="noreferrer noopener" href="https://www.reddit.com/r/SteamDeck/" target="_blank">Steam Deck subreddit</a> is always posting workarounds to get things working a bit better</li></ul></li></ul>

<h4>So you want to install SteamOS 3?</h4>

<p>To install SteamOS 3 you will first need to download <a rel="noreferrer noopener" href="https://github.com/theVakhovskeIsTaken/holoiso" target="_blank">HOLOISO</a> and flash a USB drive with it. This is a fairly simple task. I used <a href="https://www.balena.io/etcher/" target="_blank" rel="noreferrer noopener">balenaEtcher</a>. Download the HOLOISO from the Github release page, download balenaEtcher, flash your USB drive and then get ready to install...</p>

<p>The computer that you will be installing SteamOS 3 on must be:</p>

<ul><li>UEFI capable</li><li>Have one of the acceptable graphics cards: <ul><li>AMD RX Vega+/APU iGPU; 4xx/5xx, 5xxx/6xxx GPU</li><li>Intel UHD 630+ iGPU</li><li>NVIDIA GTX 9xx+ iGPU/GPUs (preferably without Optimus [PRIME])</li></ul></li><li>Preferably have a wired internet connection</li></ul>

<p>Stick that USB drive in the computer, boot to it, and follow the on-screen prompts. In less than 10 minutes I had a working SteamOS 3 install. Installation worked without issue on my system:</p>

<ul><li>Intel 11077k</li><li>Nvidia RTX 2070 Super</li><li>32 GB RAM </li></ul>

<p>I did not have an additional viable computer to install the OS on, so I chose to install it to an external SSD using a USB 3 adapter. This is certainly a storage bottleneck, but allows me the ability to easily switch back to Windows 11 when I am done testing. Many of the minuet hiccups or lag spikes can easily be explained by this storage bottleneck. All games were tested with as close to a native 3440x1440 resolution that was allowed. Games tested were:</p>

<div class="table-center">

| Game Title | Library | Settings | FPS |
| :--- | :--- | :--- | :--- |
| Metal Gear Solid V : Ground Zeroes | Steam | Max | 60 |
| Doom Eternal | Steam | Max | 120-130 <br>(slight dips <br>into 110 territory) |
| Ghostrunner | GOG (via HGL) | Max | 60-90 |
| Control | Epic (via HGL) | High<br>Medium | 45-60<br>60-70 |
| Ion Fury (Windows) | GOG (via HGL) | Max | 120 |
| Spiro Remastered Trilogy | Steam | Ultra<br>FPS Unlimited<br>120 FPS Limited | 140-160<br>120 |
| Crash Bandicoot N'Sane Trilogy | Steam | Ultra | 120 |
| Shogo <br>(No Launch) | GOG (via HGL) | NA | NA |
| Horizon Zero Dawn<br>(No Launch) | GOG (via HGL) | NA | NA |

</div>

<p>Games can be a mixed bag. Some didn't run at all, but those that did ran very well, especially modern games that did not require an external launcher (uPlay). <a href="https://www.protondb.com/" target="_blank" rel="noreferrer noopener">ProtonDB</a> may shed some light on what games will likely run well, or at all...</p>

<p>So, is SteamOS 3 worth your time? Can it replace your Windows desktop? Generally speaking, SteamOS 3 takes a standard Linux OS experience and kicks it into gaming overdrive. Tons of applications are available in Discover (the app store), and online. Proton can run a lot of Windows applications. It really depends on what you use your computer for though. If you have only ever used Windows operating systems then you'll likely want to wait until this OS is iterated a few more times before switching. Likewise, if you play games that are not supported by Proton. However, if you are a tinkerer, this is the place for you. There are so many neat things to fiddle with on the Steam Deck and in SteamOS. At a minimum, I recommend trying it out and see if it checks enough boxes for you to switch. It doesn't for me, yet. I have work-related software that doesn't appear to run well on the OS, but I will revisit it routinely to check on the progress. I really enjoyed the OS experience, and cannot wait to get my hands on a Steam Deck.</p>
