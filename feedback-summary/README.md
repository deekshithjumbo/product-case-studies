# Weekly feedback summary

**Turn 50 customer comments into one weekly email**

An n8n workflow that reads customer comments from a Google Sheet, removes private details, labels each one with Gemini, and emails a summary.

AI workflow · Customer feedback · Tested on a small sample

## The problem

Feedback comes from support tickets, Slack, app reviews and surveys. Reading all of it takes time, so urgent problems get buried.

## What I did

- Removed private details before any comment reached the AI.
- Asked for three labels on each comment: theme, sentiment and severity.
- Compared the AI's labels with an answer key and wrote down what it got wrong.

## The decision that mattered

Check the AI before trusting it. Its email said feedback was “dominated by high-severity friction” when only 4 of the 24 comments in the top three themes were high severity.

## Labels that matched the answer key

| | Number |
|---|---|
| Sentiment | 14 of 15 |
| Severity | 11 of 15 |
| Theme | 10 of 15 |

15 comments, 45 labels, 35 matched.

## Pictures of the work

The n8n workflow, from the Google Sheet to the email, with the privacy step before the AI.

![The n8n workflow, from the Google Sheet to the email, with the privacy step before the AI.](feedback-workflow.webp)

My write-up, including what the AI got wrong and what I would change.

![My write-up, including what the AI got wrong and what I would change.](feedback-writeup.webp)

## What is not proven yet

The check used only 15 comments, and an AI assistant suggested most of the answer key. Next I would add rules for comments that fit two themes, and allow the words “high severity” only when the counts support them.

---

[All case studies](../README.md) · [This project on my portfolio](https://chillampally-deekshith.vercel.app/work/feedback-summary/)
