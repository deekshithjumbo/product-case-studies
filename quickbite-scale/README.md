# QuickBite at scale

**Find what breaks first when a food app grows 400 times**

![Find what breaks first when a food app grows 400 times](qb-cover.webp)

A plan for taking a fictional food delivery app from 5,000 to 2 million users, with the maths shown and a simulator you can play with.

System design brief · Food delivery · Plan written

> **Note:** QuickBite is a fictional company. The numbers are paper estimates.

**[Try the growth simulator](https://chillampally-deekshith.vercel.app/demos/quickbite-scale/)** · [Read the PDF](quickbite-scale.pdf)

## The problem

The team cannot rebuild everything at once. It needs to know which part will struggle first, when that will happen, and what can safely wait.

## What I did

- Worked out the busiest dinner hour: about 5,000 rider locations are saved every second, against 139 saves for orders and payments.
- Found when it matters: rider locations alone reach my planning limit at about 400,000 users.
- Turned the plan into three steps, each with a trigger, so the team does not build too early.
- Decided what must be exact, such as payments, and what can be a little old, such as ratings.
- Worked through four failures, from a false “order failed” message to a deleted orders table.
- Built a simulator where you can change the number of users and see the effect.

## The decision that mattered

Move only live tracking out, and only when it gets close to its limit. Orders and payments stay under 15% of the limit even at 2 million users, so splitting the whole app would add work without solving a problem.

## Saves per second at 2 million users

| | |
|---|---|
| Rider locations | 5,000 |
| Orders and payments | 139 |

Paper estimates for a busy dinner hour. Assumes 1% of users are active riders sending a location every 4 seconds, 50,000 orders an hour, and 10 saves for each order.

## Pictures of the work

Rider locations reach the planning limit at about 400,000 users. Orders never get close.

![Rider locations reach the planning limit at about 400,000 users. Orders never get close.](qb-limit.webp)

Three steps, each with a trigger, so nothing is built too early.

![Three steps, each with a trigger, so nothing is built too early.](qb-steps.webp)

The whole system at 2 million users. Only the yellow part leaves the main app.

![The whole system at 2 million users. Only the yellow part leaves the main app.](qb-system.webp)

The maths behind the main finding.

![The maths behind the main finding.](qb-load.webp)

What must be exact, and what can be a little old.

![What must be exact, and what can be a little old.](qb-exact.webp)

What a 4-minute outage costs, in words a finance team can use.

![What a 4-minute outage costs, in words a finance team can use.](qb-outage.webp)

## What is not proven yet

QuickBite is fictional and these are paper estimates. The limit of 1,000 saves a second is a number I chose for planning. A load test would replace it and show whether tracking really struggles first.

---

[All case studies](../README.md) · [This project on my portfolio](https://chillampally-deekshith.vercel.app/work/quickbite-scale/)
