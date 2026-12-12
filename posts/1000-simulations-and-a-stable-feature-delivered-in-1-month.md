---
title: "1000 Simulations and a Stable Feature Delivered in 1 Month"
description: "How we tested Little World's 24 Gespräche advent calendar with around a thousand simulated conversations and still shipped it in a single month."
date: "2026-12-01"
featured: true
postOfTheMonth: false
author: "Tim Schupp"
coAuthors: ["Little World", "Tim Benjamin Software"]
categories: ["AI", "DevelopmentUpdates"]
tags: ["Open-Chat", "Little World", "Simulations", "LLM", "Testing", "Social-Tech"]
image: "/static/assets/little_world_simulations/cover.jpg"
video: "/static/assets/little_world_simulations/preview.mp4"
youtube: "VG92BrrRyJI"
---

Hello everybody.

At [Little World](https://little-world.com) we just launched this year's [24 Gespräche](https://24gespraeche.de/) advent calendar. It was chaotic, it shipped on time, and I'm fairly sure we could not have built and validated it in a single month without the simulation work I want to write about here.

### The feature

Little World is a non-profit platform that pairs German speakers with people who are new to Germany for one relaxed 30-minute conversation every week. For the advent season we built the [24 Gespräche](https://24gespraeche.de/) calendar: a small, time-boxed campaign where companies and individuals can "open a door" and gift a conversation to someone who just arrived.

A campaign like this is only live for a few weeks. It is time-sensitive, public-facing, and has a surprising number of moving parts: gifting, claiming, matching, notifications, and all the states in between. A bug on day one is a bug you cannot really afford - and there is no second advent.

### No time to test it the old way

Normally I would validate a feature like this by hand: click through every flow, try the obvious edge cases, and hope I remembered the weird ones. With a small team, a feature built on short notice, and a fixed launch date inside a single month, there was no room for weeks of manual QA.

So we changed the approach: instead of testing the feature ourselves, we let simulated users test it for us.

### Simulated users, real workflows

We described the journeys a real participant could take and let agents walk through them against a running instance. They opened doors, gifted conversations, accepted them, came back later, used the wrong link, opened the same door twice, and generally behaved like people do when they are in a hurry.

Most runs were boring - which is exactly what you want. The interesting ones showed us broken states, confusing copy, and flows that only fell apart after a few steps. Because every run left a trace, we could see where it went wrong and fix the cause instead of guessing.

We ran the sessions through open-chat, the agent and orchestration tooling I use for automation, but the tool was not the point. The point was that the tests behaved like users instead of like scripts.

### The result

The calendar shipped on time and held up. From first commit to launch it was about a month, and the simulations let us build and test at the same time. I don't think a timeline that short would have been realistic with manual QA alone.

### What I'm taking away

For small teams, simulated users are a very practical form of QA. They are not a replacement for careful engineering or a final human check, but they cover the long tail of "what if someone does this in the wrong order?" far faster than I can click through it.

I'll write more about the general pattern later. For now, go open a door at [24gespraeche.de](https://24gespraeche.de/) and gift someone a conversation.

Cheers Tim
