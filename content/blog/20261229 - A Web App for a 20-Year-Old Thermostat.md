---
title: A Web App for a 20-Year-Old Thermostat
slug: a-web-app-for-a-20-year-old-thermostat
draft: false
date: 2026-12-29
categories:
  - blog
  - projects
  - technology
  - home-automation
---
## TLDR

I wrote a web app for my Carrier ComfortZone II zoning system. It runs in a Docker container on my Unraid server, talks to the HVAC panel over a little USB adapter, and gives me a dashboard, history charts, alerts, and Home Assistant integration. It is free, open source, and (as of this writing) it is in the Unraid app store. Why? How? Did anything catch fire? Read on!

## What is a ComfortZone II?

My house was built in the 70's, and has been renovated a few times over the last few decades. 
- There is an old water heater abandoned in my attic, likely because the newer HVAC air-handler blocked it's removal when it was to be replaced. 
- The garage was extended to be nearly four times larger, and the roof line was adjusted to match. I routinely hit my head on the staircase cuts on the old roof decking in the attic. 
- The master bathroom was renovated, adding a large, but difficult to contain half-height wall corner shower, and a jetted tub! The electrical and insulation above show just how much better things got between 1975 and 199X. 
- Old Nutone intercoms were in every room, but connected to nowhere, since the head unit was removed during a kitchen remodel. The intercom wires litter the attic space, some stapled to rafters and cross beams, some just on the attic floor, all terminating to nothing in the wall.
I could go on, but the point is that none of the remodels in the last ~2 decades have updated the thermostat. The HVAC was replaced and upgraded to a newer Rheem unit, and the outside compressor component was replaced by me about 3 years ago, but the thermostat, the thingy that tells the stuff to turn on, be cold or hot, and stop... That is still a Carrier ComfortZone II.

If you have never met one, the Carrier ComfortZone II is a zoning controller. One central panel runs the furnace and air conditioner, and motorized dampers in the ductwork open and close so that different rooms (zones) can be different temperatures. Each zone gets its own hardwired temperature sensor. It is a clever system, and my first zoned-HVAC system.

There is so much to like about this thing... 
- It allows efficient and targeted heating and cooling, which can save money and rapidly adjust the temperature of the rooms you want. 
- I can keep the master bedroom zone off or 'Out' throughout the day, since no one is really in there. This closes the damper to that zone so heating and cooling isn't wasted on an area that isn't in use. This means that the other areas of the house can cool/heat quicker, and the HVAC doesn't need to stay on as long. 
- I can keep the kids' rooms at different temperatures than the other rooms. 
- Each zone can have a separate schedule for 4 blocks of time per day. That is a lot of flexibility!

It is also a system from a different era. 
- There is no app, no Wi-Fi, no cloud, and no API. Just a wall mounted thermostat, a set of 20+ page installation and owners manuals, and a main board hidden in one of my hallway closets. 
- The controls are clunky, and it's easy to mess up programming things. [Page 4](https://archive.org/details/carrier-comfort-zone-ii-owners-guide/Carrier%20Comfort%20Zone%20II%20Owner%27s%20Guide/page/n3/mode/2up) of the Owners Manual actually has a paper zone schedule to help you not lose track of things.
- The dampers are old, and some have failed and needed to be disassembled and replaced. This was discovered when the damper to my office failed closed, and my office (with all these computers) heated to ~83F while I was presenting during a meeting... Turbo fun.
- The thermostat panel is in the hallway, and is the temperature sensor for zone 1, which is literally represents over half of the house. The dining room, kitchen, breakfast nook, bar area, foyer, living room, and other foyer all fall under zone 1. This is an issue because the temperature in the hallway is always very different than the temperature in the rooms in the zone with windows. There is always an offset needed to get things comfortable, and even after eight years living here, I have yet to get it right!

Really, I wanted the Nest experience. I had one at my previous house, and it was so nice! Just being able to change the temperature from my phone; the future! I had done research on potential thermostat replacements in the past, and the truth is that there aren't many residential zoned systems out there, and even fewer that would be compatible with the ComfortZone II. The leading recommendations are either lock all dampers open and convert to a single smart thermostat, like a Nest or Ecobee, or buy a thermostat for each zone and interface things with the existing system to have it control the zones, but the thermostats control whether heat or cold is requested. Neither is really what I wanted. I thought about just bolting an ESP32 on to the thermostat panel and soldering leads to the button contacts, but I didn't want to break the existing panel... So, I just did... Nothing.

## So, what was the itch?

I live in Louisiana, and we are now solidly in our winter season. Louisiana winter is different than winter in most of the US, and probably the world (but I haven't been to most of the world, and I don't like to generalize!) We have hot summers routinely in the triple digits, not much of a spring or fall, and then winters that can dip into the low 30's, for maybe two or three (typically non-consecutive) weeks. This is nothing compared to winters in a lot of other places, I know. But, Louisiana isn't built for snow or cold, and neither are the people! The thermostat panel is in the hallway... And recently, I needed to change the temperature in the master bedroom at night. I woke up cold, and as I crept out from under the covers I was met with the frigid reality. Apparently Snowmiser was in my house somewhere... Begrudgingly, I adventured into the hallway and adjusted the temperature to the master bedroom, and the kids' rooms, and then ran (but not too fast) back to my bed. Strike 1.

Not the following night, but soon after, on a night very similar, my wife, whom I love dearly, asked me if I could adjust the temperature in the room. I did it; I braved the ice and sleet and abominable snowmen... I passed the petrified frozen remains of explorers that came before me... But I did it! And then I raced back into bed. Strike 2...

I did not wait for a 'Strike 3'. I was cleaning out the hallway closet recently. I have acquired a substantial amount of backpacks from the various conferences I have attended, and needed to purge! While in the closet I opened the ComfortZone II's main board cover, and just looked at it. It is decently labeled, with twisted pairs of wires coming in through the attic and terminating at various blocks on the board. Then, I noticed it. I noticed something that I missed before. Something that changed everything. I saw where the wall panel was connected to the board; V+, RS+, RS-, VG, for the voltage and ground, and data send/receive. And right below those terminals was another communication bus that was empty! I checked the [Installation Manual](https://archive.org/details/carrier-comfort-zone-ii-owners-guide/Carrier%20Zonekit%20Installation%20and%20Startup%20Instructions/page/6/mode/2up) to be sure, but there it was! How did I miss that before?! If this was something I could wire up to an ESP32 and have it 'learn' commands by watching what I did on the hallway panel, well, we would be in business. And that opened up so many more possibilities too! Dare I dream?

## Standing on the shoulders of giants

I did not figure out the protocol. Someone else did, years ago. **[cz2](https://github.com/ronisaacson/cz2)** by Ron Isaacson is a Perl script that speaks the ComfortZone II's RS-485 language. It reads the panel, and it can write to it. None of my previous searches ever found this project, but somehow I found it this time! 

Ron did the hard part. Everything else is plumbing and gold plating. A small Python web app (Flask) runs `cz2` for me, remembers what it sees, and serves it up as a web page and an API. Credit where it is due: without Ron's work this would have been a very different (and much harder) project.

The physical part is a [USB-to-RS-485 adapter](https://www.amazon.com/dp/B081MB6PN2) plugged into my Unraid server and wired to the panel's bus. The wall thermostat panel keeps working exactly as before and my controller is just a second device on the parallel communication bus. But wait, what about the ESP32? Power. Not computational power, actual zappy-zappy power. The ComfortZone II runs on 24V, and I would need to step that down to use an ESP32 or a Pi. The easier option was to just feed an 8ft CAT-5e cable through the wall to the server and not worry about it. Maybe that will change in the future! 

## The "development cycle"

I did not sit down with a grand plan. I started with a basic requirement of "I need to be able to change the temperature of a zone from my phone." This was the first full project that I built with Claude Code. (boo hiss, yeah yeah) The significant development milestones went something like this:

1. **Read the panel.** Zones, setpoints, mode, what the equipment is doing. A web page that shows it.
2. **Write to the panel.** Change a setpoint, set the mode to cool or heat..
3. **Remember things.** History charts, runtime tracking, an estimated cost.
4. **Do things for me.** Away mode, timed holds ("warm the office for two hours"), scenes ("Guests", "Sleeping in"), and rules that react to the weather forecast.
5. **Tell me when something is off.** Health checks (a zone that never reaches its setpoint, a compressor short-cycling), Pushover alerts, a filter-change reminder.
6. **Play nice with the house.** MQTT and Home Assistant discovery, blueprints, and a generated dashboard.
7. **Make it easy for other people.** A guide with a `?` on every control, a searchable help page, an Unraid app-store listing, and a Docker image that builds for both x86 and ARM.
8. **Graph everything.** A Prometheus `/metrics` endpoint and a ready-made Grafana dashboard.

This was over a few days when I was off from work during the Christmas holiday. A few days to go from nothing to this... At some point (between milestones 5 and 6, I think) my mindset shifted from this remaining a personal project just for me to me publishing the repo and app via the Unraid App Store. I have repos out there, but never an App!

## "But I don't have a ComfortZone II!"

Fair! Neither will most people reading this. 1998 was a long time ago, and if you can you should probably upgrade. Honestly, I would be surprised if the 'Downloads' number on the Unraid App page ever increments. Even so, I added a **mock panel**. Set one Docker variable (`MOCK_ONLY=true`) and the app pretends to be an HVAC system, with a little house that heats and cools and drifts toward the outdoor temperature. A pop-out window lets you change any value a real panel could report, and you can even make the panel "fail" to see how the app reacts. It came out of a desire to test scenarios without cycling against my own real HVAC, and now you get to play along too!

## About the AI in the room

In this post, and in other blog entries, I have always disclosed the use of AI. With the exception of `cz2` by Ron, this project was completely written with AI. I wrote none of it. I supplied the problem, the desired solution shape, the guidance, the general ideas, the articulation, the deployment surfaces and deployment packaging requirements, and I supplied the user feedback. I did not write the code, package the app, write or run the tests. I experienced the project. 

It is weird. I will work on a separate post about those feelings and link it here when it is ready. But, yeah, I've got thoughts!

## Is it any good?

I will say this much: it has over 200 automated tests, a CI pipeline, and a release process, which is more engineering rigor than any of my college projects ever got, and nearly as much as my professional projects get today. It also ships as a multi-architecture Docker image, so it should run just about anywhere Docker does. It is good, but the tests and docker and pipelines... That isn't what makes it good.

What makes it good is that I can change the temperature of my room from my phone while I am pleasantly snuggled in bed. That was the problem, and it is solved.

## Want to try it?

- **Code and docs:** [github.com/therealgill/comfortzone-ii-controller](https://github.com/therealgill/comfortzone-ii-controller)
- **Unraid:** Search for "ComfortZone" or [click here](https://ca.unraid.net/apps/czii-controller-1pt28w11ky6ox1).
- **No HVAC?** Run it in mock mode and poke around.

It is MIT licensed, so take it, break it, make it yours. If you have a ComfortZone II and try it, I would love to hear how it goes.

## What's next?

I am currently thinking about custom temperature and humidity probes (an ESP32-C3 Super Mini and a DHT22, because of course) so the house can tell the controller what each room actually feels like, not just what the wall thermostat thinks. But that is a story for another post.

Thanks for reading!
