# Instagram Reach Explainer: the full plan

Chillampally Deekshith · Version 2, December 2026

> A learning project, not connected with Instagram. The creators and their numbers are imagined. Targets and starting points are my assumptions.

## 1. The problem

When a reel reaches fewer people, a small creator wants to know two things. Was it really low? If so, why?

Instagram already shows many numbers and some comparisons. For example, it shows a reel's [skip rate next to your typical one](https://formatfinder.onepeakcreative.com/resources/glossary/instagram-skip-rate). The creator still has to put these together. If they guess wrong, they change things that were fine.

## 2. Who it is for

Creators with under 10,000 followers, who have no team to read the numbers for them.

- **Riya, 21,** a student in Hyderabad with about 2,500 followers. One reel reached 12,000 people and the next reached 390. She starts copying random trends.
- **Arjun, 27,** runs a finance-tips page after work. He wants one clear answer, not a course on analytics.

Both are imagined. I have not interviewed creators yet.

## 3. The solution

After a reel has settled, show one short result: was the reach normal for you, what is the likely reason, and what is one thing to try.

### How it decides

1. Take the creator's last 10 reels. Set aside the best and the worst. The other eight make the **usual range**.
2. If the new reel is inside the range, say it is normal and stop.
3. If it is outside, compare three numbers with this creator's own usual numbers: skip rate, average watch time, and sends for every 100 people reached.
4. Show the number that moved most, if it moved by 20% or more.
5. If none moved that much, say "we don't know why".

I chose these three because Instagram's head has named [watch time, likes and sends](https://www.socialmediatoday.com/news/instagram-shares-algorithm-insights-for-2025/738034/) as its top signals, and skip rate shows whether the opening worked. The 20% line is my starting guess.

### Why not the average?

Version 1 compared each reel with a 30-day average. I tried that on ten sample reels:

`420, 380, 510, 340, 460, 12000, 390, 530, 360, 440`

| | Old rule: average | New rule: usual range |
|---|---|---|
| Compared with | 1,583 | 360 to 530 |
| Reels called low | 9 of 10 | 1 of 10 |
| A new reel that reaches 1,450 | "Below average" | "Higher than usual" |

One viral reel makes every normal reel look like a failure. That would discourage the same people the feature is meant to help.

### Examples

| New reel | Reach | What changed | What the creator sees |
|---|---|---|---|
| Monday outfit | 410 | Nothing | This reel did fine. There is nothing to fix |
| Outfit try-on | 240 | Skip rate 62%, usually 45% | More people than usual left in the first 3 seconds. Show the result first |
| Thrift haul | 1,450 | 4.8 sends for every 100 people, usually 2.1 | More people than usual sent it to a friend. Make one more on this topic |
| College fest vlog | 290 | Nothing clear | We don't know why. Don't change your style because of one reel |

## 4. What is in the first version

| Priority | Feature |
|---|---|
| Must | Usual range, with "lower", "normal" or "higher" |
| Must | One likely reason and one thing to try |
| Must | "We don't know why" when nothing is clear |
| Should | "Was this helpful?" on every result |
| Later | Best time to post, and a weekly summary |

**Left out on purpose:** promising more reach, explaining how the ranking works, and accounts above 10,000 followers.

## 5. Other options I considered

| Option | Why not |
|---|---|
| A page of general tips | It is not about the creator's own reel |
| Explaining the full ranking system | People would use it to cheat, and it would not answer "what do I do next?" |
| More charts | The creator would still have to work out what they mean |

## 6. How I would measure it

**Main measure:** of the creators whose reel fell below their usual range, how many post again within 7 days?

| | Version 1 | Version 2 |
|---|---|---|
| Goal | 25% to 40% | 25% to 28% |
| Who is counted | Everyone who viewed the feature | Creators whose reel was low, whether or not they opened it |

- **Smaller goal.** One short message is unlikely to move people by 15 points.
- **Right people.** Version 1 counted people like Riya, who already posts 3 or 4 times a week and would post again anyway.
- **Fair test.** People who open a new feature are often the keenest. Comparing only them would make it look better than it is.

To find a rise from 25% to 28%, the test needs about 3,400 creators in each group (95% confidence, 80% power). The 25% is an assumption, so the first job is to replace it with the real number and work this out again.

**Signs that it is doing harm:** more creators say the reason is wrong, reels start to look the same, or more low-quality reels get posted.

## 7. Launch

1. **Talk to 5 to 8 small creators.** Show them a result and ask what it means in their own words.
2. **Safety check with 5% of creators in India.** Look for wrong or confusing results.
3. **A/B test.** Half the eligible creators see it and half do not.
4. **Everyone,** if the main measure rises and there are no signs of harm.

## 8. What could go wrong

| Risk | What I would do |
|---|---|
| The reason is wrong | Say "likely reason", ask if it helped, and say "we don't know" when it is not clear |
| Everyone copies the same tips | Watch whether reels become more alike, and keep tips tied to the creator's own numbers |
| New creators have too little data | Wait until they have posted 10 reels |
| Small numbers jump around | For a reel with 5 sends, one more send changes a lot. A real version needs a minimum count |

## 9. What I still need to find out

- What is the real share who post again after a low reel?
- Is 20% the right line? Is 10 reels enough?
- Do creators feel better or worse after reading "this is normal for you"?

---

[Case study](README.md) · [Try the demo](https://chillampally-deekshith.vercel.app/demos/instagram-reach/)
