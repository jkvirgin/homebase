---
name: review
description: A weekly look back with the reader to see how the week matched their values, and to tune the rules so planning gets more like them. Use for "weekly review", "review my week", "assistant review", "are my rules right", "what have you learned about me", "train my assistant", or a scheduled weekly run.
---

# Weekly review

A short conversation that makes next week's plans more like the reader. This is where the assistant learns the most.

## Read

From the assistant folder (`~/Homebase/assistant`; see the `setup` skill): `values.md`, `rules.md`, `habits.md`, this week's rows in `habits-log.csv`, this week's `decisions.md` entries and `plans/`. Google Calendar for the past week and the next one (read only). If the trainer plugin is set up, its `log` skill's `week`.

## Show

```
**TL;DR:** <one or two lines: how the week went against their top values>

- Values: <for each top value, enough time or not, one line>
- Habits: <done versus target, one line each>
- Decisions: <how many you made, how many they agreed with>
- Next week: <the one thing to protect, and anything already crowded>
```

## Tune, a few questions only

Ask at most three, one at a time, and change files only on a yes:

1. Any rule overridden more often than it held: "You changed this 3 times: <rule>. Should it be <new wording>, or should I drop it?"
2. A value that got little time two weeks running: "Is <value> still in your top five, or should I plan more of it?"
3. One teaching question from the week, built from a real choice: "When <situation> happened, you picked <X>. Is that always the case, or was it because <reason>?" Turn a clear answer into a rule.

After the questions:
- Update `rules.md` and `values.md` (with the date) for each yes.
- Save the review to `reviews/YYYY-MM-DD.md`.
- Offer to plan next week with the `plan` skill.

## Every answer

- TL;DR first, then a short outline. No paragraphs.
- Check today's date before you write one; write dates with the day of the week.
- Celebrate what went well in one line; do not lecture about what did not.
