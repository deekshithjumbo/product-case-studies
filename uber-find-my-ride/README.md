# Uber Find My Ride

**Your driver is at the pin. You are across the road.**

A survey of 12 riders about the minutes after booking, and a clickable demo of Spot check, one question that fixes the meeting place before the driver arrives.

[Try the demo](https://chillampally-deekshith.vercel.app/demos/uber-find-my-ride/) · [Read the PDF](uber-find-my-ride.pdf) · [See it on my portfolio](https://chillampally-deekshith.vercel.app/work/uber-find-my-ride/)

![The demo. The rider is across the road from the pin, so the app asks one question. The street and minutes are made up.](uber-demo.webp)

## The problem

9 of the 12 riders had struggled to meet a driver at least once. After booking, 9 of the 12 stay at the pin or wait for a call, so a wrong spot can go unnoticed until the driver is there.

## What I did

- Surveyed 12 riders about their pickups.
- Checked my first report against the answers and corrected three claims that went too far.
- Looked at what Uber already offers, so I would not suggest something that exists.
- Built a demo where you stand in the wrong place and book a ride, with and without Spot check.

## The decision that mattered

Ask one question only when the phone and the pin disagree. My first plan was better pickup spots, but Uber already suggests them and only 2 of the 12 riders asked for that.

## What riders told me

| | Number |
|---|---|
| Struggled to meet the driver | 9 of 12 |
| Had a ride cancelled | 9 of 12 |
| Stay at the pin or wait for a call | 9 of 12 |
| Worried about fees or lost time | 8 of 12 |
| Want walking directions or a photo | 8 of 12 |

My survey of 12 riders. A small sample, and 7 of them usually get picked up at home.

## What I corrected

- I wrote that fear of fees hurts more than waiting. The answers were a tie, 4 and 4.
- I ranked new pickup spots first. 4 riders wanted walking directions, 4 wanted a photo or landmark, and only 2 wanted suggested spots.
- I called the pin the root cause. Only 1 rider blamed it, so that is my reading and still needs a test.

## How I would test it

- Watch 10 real pickups. Stop if fewer than 3 riders are away from their pin.
- Show the demo to 8 riders. Fix it if fewer than 6 understand the question without help.
- Then run a small live test and count rides where the two people meet without a call.

## Pictures of the work

The survey results from 12 riders.

![The survey results from 12 riders.](uber-results.webp)

Three claims in my first report that I corrected.

![Three claims in my first report that I corrected.](uber-review.webp)

How I would find out if I am wrong. Not run yet.

![How I would find out if I am wrong. Not run yet.](uber-test.webp)

A page from my first report, kept as it was. The corrections above apply to it.

![A page from my first report, kept as it was. The corrections above apply to it.](uber-survey.webp)

## What is not proven yet

Twelve people show a direction, not a proof. I have not watched real pickups or talked to drivers, and Spot check has not been tested with riders.

## Sources

- [Pickup spots, Uber](https://www.uber.com/ride/how-it-works/pickup-spots)
- [Side of the street for drivers, Uber](https://www.uber.com/newsroom/smooth-pickup-experience)
- [Uber adds live location sharing, TechCrunch, 2017](https://techcrunch.com/2017/11/20/uber-adds-live-location-sharing-and-more-for-easier-pickups/amp/)
- [Uber launches airport guides, Axios, 2023](https://www.axios.com/local/san-francisco/2023/03/07/uber-launches-airport-guides-san-francisco)

---

[All case studies](../README.md)
