# QuickBite at scale

**Plan a food app's jump from 5,000 to 2 million users**

A system design brief for a fictional food delivery app, written so product and engineering can make the same trade-offs together.

System design brief · Food delivery · Plan written

> **Note:** QuickBite is a fictional company. The numbers are paper estimates.

**[Open the visual guide](https://claude.ai/artifact/PNjGxC3Fa9fbc6zzWMUQvE)**

## The problem

At 400 times the users, everything cannot be rebuilt at once. The team needs to know what breaks first.

## What I did

- Estimated the load: 20,000 riders sending a location every 4 seconds is about 5,000 writes a second.
- Decided what must always be right, such as payments and orders, and what can be slightly old, such as menus.
- Wrote practice drills for likely incidents.

## The decision that mattered

Keep one well-organised app and split out live tracking first. It has the heaviest load and the least need to sit with everything else.

## Pictures of the work

The first diagram in the visual guide: what happens when someone opens the app.

![The first diagram in the visual guide: what happens when someone opens the app.](qb-map.webp)

## What is not proven yet

These are paper estimates for a fictional company. A load test would show whether tracking really breaks first.

---

[All case studies](../README.md) · [This project on my portfolio](https://chillampally-deekshith.vercel.app/work/quickbite-scale/)
