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
video: "VG92BrrRyJI"
---

Hello everybody.

At [Little World](https://little-world.com) we just launched our [24 Gespräche](https://24gespraeche.de/) advent calendar for this year - and it turned out to be one of the smoothest releases we've had.

### The feature

Little World is a non-profit platform that pairs German speakers with people who are new to Germany, for one relaxed 30-minute conversation every week. For this year's advent season we built the [24 Gespräche](https://24gespraeche.de/) calendar: a small, time-boxed campaign where companies and individuals can "open a door" and gift a conversation to someone who just arrived.

A campaign like this is only live for a few weeks, it is time-sensitive, and it has a surprising number of moving parts. A bug on day one is a bug you can't really afford - and there is no second advent.

### No time to test it the old way

Normally I would validate a feature like this by hand: click through every flow, try the obvious edge cases, and hope I remembered the weird ones. But with a small team and a fixed launch date inside a single month, there was simply no room for weeks of manual QA.

So we did what I've been doing more and more of lately - *we let the machines test it for us*.

### ~1000 simulations with open-chat

Using [open-chat](https://github.com/msgmate-io/open-chat-go) - my open-source "AI" orchestration tool-kit - we ran hundreds of simulated sessions against the feature before it ever went live.

Instead of writing a brittle script for every path, we let agents actually *use* the thing the way a real user would: opening doors, gifting conversations, receiving them, coming back later, doing things in the wrong order, and generally misbehaving in all the ways real people do. Every run left a trace we could inspect, so whenever something broke we could see exactly where and why.

In the end that was roughly a thousand simulations - far more coverage than any amount of manual clicking would have given us in the time we had.

### The result

The feature shipped on time, stable, delivered in about a month from first commit to launch.

The part that matters to me isn't the number. It's that *I never had to choose between shipping and testing* - the simulations gave us the confidence of extended QA without the calendar cost.

### Outlook

I'll write more about this pattern - agents driving real workflows and testing the products they run on - and how I use open-chat to run these kinds of simulations at Little World and beyond. For now, go open a door at [24gespraeche.de](https://24gespraeche.de/) and gift someone a conversation.

Cheers Tim
