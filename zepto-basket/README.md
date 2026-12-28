# Zepto basket growth

**Help first. Pay for rewards only if the maths works**

A plan to raise Zepto’s average order from ₹387. I started with a ladder of rewards, checked the maths using public figures, and changed my plan.

Growth plan and prototype · Quick grocery

[Try the basket and calculator](https://chillampally-deekshith.vercel.app/demos/zepto-basket/) · [Read the 8-page PDF](zepto-basket.pdf)

## The problem

Zepto’s average order was ₹387 after discounts, against ₹504 at Instamart and ₹525 at Blinkit. A delivery trip costs about the same for one item or six, so small orders make each trip harder to pay for.

## What I did

- Replaced the blanks in my first version with public figures from January to March 2026, and compared all three apps after discounts.
- Checked my reward idea. At an 18% gross margin, a ₹20 reward needs ₹111 of extra shopping just to pay for itself.
- Designed a basket builder that suggests up to three items to finish what the shopper came for, and stays quiet when the basket is urgent.
- Built a clickable basket and a calculator so anyone can change my assumptions.

## The decision that mattered

Start with helpful suggestions and move rewards to later. A reward also pays people who were going to spend that much anyway. A good suggestion costs nothing when it is ignored.

## Average order after discounts

| App | Average order |
|---|---|
| Zepto | ₹387 |
| Instamart | ₹504 |
| Blinkit | ₹525 |

January to March 2026. Datum Intelligence, from company filings. Zepto’s figure includes some advertising and membership income.

## The goal and the test

- My first target was +10% to 15%. With a ₹60 item, even +10% needs 65 in 100 orders to accept a suggestion, so I lowered it.
- The new goal is ₹387 to about ₹399. One in five orders adding a ₹60 item would do it. Both numbers are my assumptions.
- Test it in 10 stores for two weeks: half the shoppers see suggestions and half see today’s app.
- Stop if fewer people finish paying, delivery gets slower or people order less often.

## Pictures of the work

Three apps compared the same way, after discounts.

![Three apps compared the same way, after discounts.](zepto-rivals.webp)

The free delivery line has moved up, and the average order is already past it.

![The free delivery line has moved up, and the average order is already past it.](zepto-line.webp)

Why a ₹20 reward can lose money. The order counts are my assumptions.

![Why a ₹20 reward can lose money. The order counts are my assumptions.](zepto-reward.webp)

The basket builder. It says nothing when someone is unwell. My concept, example prices.

![The basket builder. It says nothing when someone is unwell. My concept, example prices.](zepto-help.webp)

Why I lowered my first target.

![Why I lowered my first target.](zepto-target.webp)

The test, with a clear point to stop.

![The test, with a clear point to stop.](zepto-test.webp)

## What is not proven yet

I found no public number for items per basket, and I have not compared my rules with what Zepto’s cart suggests today. I would do that first, then ask 5 to 8 shoppers why they stopped at one item.

## Sources

- [Datum Intelligence: average order of each app](https://daily.datumintell.com/daily-content/charts/qc-basket-gap-aov-q4fy26.html)
- [Business Today: 18% gross margin and order value, from DAM Capital](https://www.businesstoday.in/markets/ipo-corner/story/zepto-ipo-blinkit-vs-instamart-vs-zepto-how-the-quick-commerce-rivals-compare-544998-2026-07-24)
- [Outlook Business: orders per store](https://www.outlookbusiness.com/corporate/how-ipo-bound-zepto-compares-with-quick-commerce-rivals-blinkit-instamart-order-volumes-dark-stores-ebitda-expansion-plans)
- [Telangana Today: free delivery from ₹199](https://telanganatoday.com/zepto-raises-free-delivery-threshold-to-rs-199-during-normal-hours)
- [Inc42: how the free delivery line moved](https://inc42.com/features/zeptos-retention-play-fewer-discounts-premium-carts-a-paid-club/)
- [BW Retail World: the ₹99 line in November 2025](https://bwretailworld.com/sector/e-commerce-marketplaces/how-pricing-is-reshaping-indias-quick-commerce-race)
- [Rozmo: ₹30 delivery fee used in the demo](https://rozmo.in/delivery-charges/zepto/)

---

[All case studies](../README.md) · [This project on my portfolio](https://chillampally-deekshith.vercel.app/work/zepto-basket/)
