# Zomato order funnel

**Why a test can say “success” while orders fall**

![Why a test can say “success” while orders fall](zomato-cover.webp)

A study of where people give up when ordering food. It compares a practice funnel with 90 real public reviews, then plans a price test that is harder to fool.

Funnel analysis and test plan · Food delivery · Plan written

> **Note:** The funnel numbers are case study data for practice. They are not Zomato’s real figures. The 90 reviews are real public reviews.

**[Try the funnel lab](https://chillampally-deekshith.vercel.app/demos/zomato-funnel/)** · [Read the PDF](zomato-funnel.pdf)

## The problem

In the practice funnel, one in three carts never reaches checkout, so fixing the price surprise looks like the obvious first job. But only 2% of the reviews mention prices or fees. Most are about what happens after paying.

## What I did

- Broke ordering into seven steps and wrote a testable fix for each of the six drop-offs.
- Sorted 90 public Trustpilot reviews by theme. 64% said support did not fix the problem.
- Compared the two sources and wrote down what each one cannot see.
- Designed a menu that shows the full delivered price before you add a dish.
- Found a flaw in my first test plan: its main measure could rise while orders fell. I replaced it.
- Built a lab where you can try to break the new plan.

## The decision that mattered

Repair bad orders first, because that evidence is real. Treat the price idea as a test, and judge it on orders per menu view. If cart starts drop from 52% to below about 47%, the idea loses orders even when it hits its target.

## What 90 real reviews mention

| | |
|---|---|
| Support did not fix it | 64% |
| Wrong, missing or damaged food | 39% |
| Late delivery | 24% |
| Prices or fees | 2% |

Public Trustpilot reviews of Zomato, June to November 2026. One review can mention several themes. Trustpilot attracts unhappy customers, so this shows where it hurts, not how often.

## Pictures of the work

The trap: one measure improves while orders fall. An example using practice data.

![The trap: one measure improves while orders fall. An example using practice data.](zomato-trap.webp)

The price idea. The bill is the same, but there is no surprise.

![The price idea. The bill is the same, but there is no surprise.](zomato-price.webp)

What 90 public reviews mention.

![What 90 public reviews mention.](zomato-reviews.webp)

The seven steps, from opening the app to getting the food. Practice data, not Zomato’s real figures.

![The seven steps, from opening the app to getting the food. Practice data, not Zomato’s real figures.](zomato-practice.webp)

How I would run the test, and when I would stop it.

![How I would run the test, and when I would stop it.](zomato-test.webp)

The ordering journey redrawn, with red boxes where people may give up. Practice data.

![The ordering journey redrawn, with red boxes where people may give up. Practice data.](zomato-screens.webp)

## What is not proven yet

The funnel numbers are practice data, not Zomato’s real figures, and I have not run the test. With real access, I would check the biggest drop first and compare the reviews with support tickets.

## Sources

- [Zomato raises its platform fee to ₹14.90, YourStory, March 2026](https://yourstory.com/2026/03/zomato-hikes-platform-fee-by-19-percent)
- [68% of food app users report hidden charges, LocalCircles survey in Outlook Business, November 2024](https://www.outlookbusiness.com/news/hidden-fees-affect-68-of-food-delivery-app-users-says-survey)
- [Advertising council clears Zomato and Swiggy of hiding prices, exchange4media, August 2024](https://www.exchange4media.com/marketing-news/asci-flags-zomato-swiggy-for-drip-pricing-136076.html)
- [Zomato reviews on Trustpilot](https://www.trustpilot.com/review/www.zomato.com)

---

[All case studies](../README.md) · [This project on my portfolio](https://chillampally-deekshith.vercel.app/work/zomato-funnel/)
