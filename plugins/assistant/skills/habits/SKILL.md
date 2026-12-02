---
name: habits
description: Keep track of the reader's regular habits: check them off, add or change them, and show how they are going. Use for "I did my", "I read today", "I skipped", "check off", "add a habit", "stop tracking", "change my habit", "how are my habits", "what habits are due", "my streak".
---

# Habits

The reader says what they did; you keep the record. Health and exercise habits that the trainer plugin tracks are logged there, not here.

## The files

In the assistant folder (`~/Homebase/assistant`; see the `setup` skill):

- `habits.md`: the table of habits (Habit, How often, When, Value it serves, Tracked in).
- `habits-log.csv`: one row per check-in, `date,habit,status,note`, where status is `done`, `skipped` or `partial`. Append with a short shell command or by editing the file; never rewrite past rows except to fix one they asked about.

## Checking in

- "I read today", "did my stretches", "skipped the call": append a row for today (or the day they say), using the habit's exact name from `habits.md`. Confirm in one line.
- A habit with "trainer" in Tracked in: log it with the trainer's `log` skill instead, and say so in a few words.
- Something they did that is not a habit yet: log nothing; ask once whether to start tracking it.

## Adding or changing

- Ask only what is missing: how often, when, and which value it serves. Add a row to `habits.md`.
- Stopping a habit: change its How often to `stopped (<date>)`; keep its history.

## How it's going

- "How are my habits": for each habit, done this week versus its target, and the current streak, in one line each. Due today first.
- Name a pattern only if it is clear from at least two weeks (for example, "reading slips on days with evening events"). Offer one small fix; the `review` skill decides bigger changes.

## Every answer

- One line first, then short bullets. No paragraphs.
- Check today's date before you log; write dates with the day of the week.
- No judgement about missed days. Just the record and what is next.
