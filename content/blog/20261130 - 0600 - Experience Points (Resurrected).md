---
title: "Experience Points: Resurrected!"
slug: "experience-points-resurrected"
date: 2026-11-30
categories: 
  - "Gaming"
  - "Experience Points"
  - "Legacy"
---

# Background

I worked (and then volunteered) at 90.9 FM KSLU, Southeastern Louisiana University's college radio station, starting in 2007 and ending in 2019. I started as an engineer, progressed to hosting a weekly 80s show, and then eventually created and hosted my own show 'The Experience Points Radio Show'. It was streamable on numerous podcast platforms and ran for nearly 10 years before life transitions suggested that I move on. Over time the MP3 files that were hosted on the KSLU servers were removed to reclaim space. I was able to save the audio and migrate it and the ExpPoints WordPress site to different hosting. I had ambitions of keeping the site active, not just accessible. But again, family, work, new hobbies, etc. all *got in the way*. The site just... was. It *was* up. It *was* accessible. It *was* annoying... 

The hosting itself became the problem. The budget hosting plan was cheap, but you get what you pay for, and I paid for all of it myself. Hosting infrastructure migrations, game-of-telephone support, and the inability to solve my own problems created a substantial amount of friction and heartburn. So, I moved the site and files to my local NAS in my garage. At some point the podcast integration plugin broke, or wanted subscription fees, or something... I let it stay broken. This was several years after the show stopped having new content. Who listens to dead podcasts? For a while I kept the NAS-hosted WordPress site alive, but it **still** wasn't an ideal hosting scenario. Power and network outages, disk failures, config errors, me bumping the server rack... I replaced the loose cable, but you get the idea.

I explored [GitHub Pages (GHP) for my personal blog and migrated it to GHP in early 2026]({{< relref "20260310 - 0000 - Here We Go... Again.md" >}}). In preparation to do the same for Experience Points, I discovered the site had been attacked: malicious PHP had been injected and the site was inaccessible. WordPress... I was done; I had spent a lot of time on this thing, and I wasn't going to waste any more. I shut down the WordPress Docker container and did something else. 

# It's Alive... Alive!

Recently I started cleaning up old files. All those episode MP3s... I needed to make a decision. It isn't an enormous amount of space to spend or save. Why not take another stab at converting the site? WordPress was still... WordPress. The malicious PHP was still there, and I couldn't trust it. But WordPress is a content management system (CMS) that builds pages dynamically from a database. Themes and plugins are interchangeable because the content itself is just text in that database. I still had the database, and it was clean; only the PHP was compromised.

I opened the database up, exported the posts and other relevant data, and then worked on transforming the exports into something that could be hosted on GHP. A few hours later, I had lift-off! [The audio files are now consolidated and accessible here]({{< relref "/exppoints/the-experience-points-radio-show.md" >}}) and [all other articles that were migrated over are here]({{< relref "/exppoints" >}}).

# Why Go Back?

So who listens to dead podcasts? Who cares about dead tech/entertainment blogs? The information isn't particularly relevant. Some of it is comically outdated at this point. Even so, this was a decade of my life. I learned so much about how to communicate and how to build things. Listening to some of these episodes reminds me of a very different time in my life. A time with different friends. A time when I valued gaming so much more than I do now. A time that seemed simpler. Some episodes are potent memories; others I barely remember. They are a part of me, and again they are available for anyone to 'experience' Experience Points.

Listen if you want. Thanks for reading.