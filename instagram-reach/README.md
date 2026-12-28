# Instagram Reach Explainer

**Tell small creators if their reach really dropped, and why**

A plan for creators with under 10,000 followers. After a reel, it says whether reach was normal for them. If it was not, it gives one likely reason and one thing to try.

**[Try the demo](https://chillampally-deekshith.vercel.app/demos/instagram-reach/)** · [Swipe through the PDF](instagram-reach.pdf) · [Read the full plan](plan.md)

![The demo. This reel reached three times the usual, and an average would still call it “below average”.](reach-demo.webp)

> **Note:** A learning project, not connected with Instagram. The creator and her numbers are practice data.

## The problem

Instagram shows creators many numbers, and even some comparisons, such as a reel’s skip rate next to their typical one. They still have to work out what it all means. So one low number can send them off to change things that were fine.

## What I did

- Wrote the first plan, which compared each reel with a 30-day average.
- Tried that rule on ten sample reels, saw it give the wrong answer, and replaced it.
- Set rules for when to give a reason and when to say “we don’t know”.
- Made a demo with sample reels, which also works with a creator’s own numbers.

## The decision that mattered

Compare a reel with the creator’s usual range, not their average. One viral reel pulls the average so high that nine out of ten sample reels look like failures.

## How it decides

- Take the last 10 reels and set aside the best and the worst. The other eight make the usual range.
- If the new reel is inside the range, say it is normal and stop.
- If it is outside, compare skip rate, watch time and sends with the creator’s own usual numbers. Show the one that moved most, if it moved by 20% or more.
- If nothing moved that much, say “we don’t know why”. A made-up reason sends people off to fix the wrong thing.

## How I fixed the success measure

- My first goal was 40% of creators posting again within 7 days, up from an assumed 25%. That jump was a wish, so I now look for 28%.
- I count only creators whose reel fell below their usual range, because they are the ones likely to give up.
- I compare everyone who was offered the feature, not only those who opened it. Finding a rise from 25% to 28% needs about 3,400 creators in each group.

## Sample reels called “below average”

| | Reels |
|---|---|
| Old rule: 30-day average | 9 of 10 |
| New rule: below the usual range | 1 of 10 |

The same ten practice reels, checked with the old rule and the new one.

## Pictures of the work

The opening page of the short PDF.

<img src="reach-1.webp" alt="The opening page of the short PDF." width="480">

Why the average misleads.

<img src="reach-3.webp" alt="Why the average misleads." width="480">

The usual range, which fixes it.

<img src="reach-4.webp" alt="The usual range, which fixes it." width="480">

One likely reason, and one thing to try.

<img src="reach-5.webp" alt="One likely reason, and one thing to try." width="480">

When there is no clear reason, it says so.

<img src="reach-6.webp" alt="When there is no clear reason, it says so." width="480">

## What is not proven yet

I have not interviewed creators, and the sample reels are practice data. The 25% and the 20% rule are my assumptions. First I would ask 5 to 8 small creators to read a result and say in their own words what it means.

## Sources

- [Instagram’s own explanation of how it ranks posts and reels](https://about.instagram.com/blog/announcements/instagram-ranking-explained)
- [Instagram’s head on watch time, likes and sends (Social Media Today, 2025)](https://www.socialmediatoday.com/news/instagram-shares-algorithm-insights-for-2025/738034/)
- [What skip rate means and where Instagram shows it (Format Finder)](https://formatfinder.onepeakcreative.com/resources/glossary/instagram-skip-rate)

---

[All case studies](../README.md) · [This project on my portfolio](https://chillampally-deekshith.vercel.app/work/instagram-reach/)
