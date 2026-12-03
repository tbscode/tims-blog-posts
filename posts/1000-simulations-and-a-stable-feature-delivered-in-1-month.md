---
title: "1000 Simulations and a Stable Feature Delivered in 1 Month"
description: "How we used open-chat to run around a thousand simulations for Little World's 24 Gespräche advent calendar, and still shipped a stable feature in a single month."
date: "2026-12-01"
featured: true
postOfTheMonth: false
author: "Tim Schupp"
categories: ["AI", "DevelopmentUpdates"]
tags: ["Open-Chat", "Little World", "Simulations", "LLM", "Testing", "Social-Tech"]
image: "/static/assets/little_world_simulations/cover.jpg"
video: "/static/assets/little_world_simulations/preview.mp4"
youtube: "VG92BrrRyJI"
---

Hello everybody.

At [Little World](https://little-world.com) we just launched our [24 Gespräche](https://24gespraeche.de/) advent calendar for this year. Honestly, it was pretty chaotic - but it shipped on time, and I'm fairly sure we could not have built and validated it in a single month without the simulation testing I want to write about here.

To be clear: this is just one short, single-case example of what I use [open-chat](https://github.com/msgmate-io/open-chat-go) for. There is a lot more to it, but I'll keep this one focused.

### The feature

Little World is a non-profit platform that pairs German speakers with people who are new to Germany, for one relaxed 30-minute conversation every week. For this year's advent season we built the [24 Gespräche](https://24gespraeche.de/) calendar: a small, time-boxed campaign where companies and individuals can "open a door" and gift a conversation to someone who just arrived.

A campaign like this is only live for a few weeks, it is time-sensitive, and it has a surprising number of moving parts. A bug on day one is a bug you can't really afford - and there is no second advent.

### No time to test it the old way

Normally I would validate a feature like this by hand: click through every flow, try the obvious edge cases, and hope I remembered the weird ones. But with a small team, a feature built on short notice, and a fixed launch date inside a single month, there was simply no room for weeks of manual QA.

So we did what I've been doing more and more of lately - *we let the machines test it for us*.

### ~1000 simulations with open-chat

Using [open-chat](https://github.com/msgmate-io/open-chat-go) - my open-source "AI" orchestration tool-kit - we ran hundreds of simulated sessions against the feature before it ever went live.

Instead of writing a brittle script for every path, we let agents actually *use* the thing the way a real user would: opening doors, gifting conversations, receiving them, coming back later, doing things in the wrong order, and generally misbehaving in all the ways real people do. Every run left a trace we could inspect, so whenever something broke we could see exactly where and why.

In the end that was roughly a thousand simulations - more coverage than we could have clicked through by hand in the time we had.

### The result

The feature shipped on time and held up, about a month from first commit to launch. I don't think that happens without the simulations - they let us build and test at the same time, and a timeline this short would not have been realistic without them.

### Outlook

Again, this is just one example of an open-chat use-case. I'll write more about the general pattern - agents driving real workflows and testing the products they run on - and how I use open-chat at Little World and beyond. For now, go open a door at [24gespraeche.de](https://24gespraeche.de/) and gift someone a conversation.

Cheers Tim
