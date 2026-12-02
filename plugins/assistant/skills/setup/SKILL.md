---
name: setup
description: First-time setup for the planning assistant: a conversation about the reader's values, priorities, routines and how they like to decide. Also for changing them later. Use for "set up my assistant", "set up assistant", "let's talk about my values", "my priorities changed", "add a value", "change my routine", or when another assistant skill finds no assistant folder.
---

# Assistant setup

Learn what matters to the reader and how they decide, so the assistant can plan and choose the way they would. Everything it knows lives in their own folder.

## The folder

- `~/Homebase/assistant/`. If the current folder contains `assistant/values.md`, use that one. Check those two places only; do not search the whole computer.
- Do not put it in Documents, Desktop or iCloud Drive; those often sync to iCloud. If they choose such a place anyway, say once that a copy would be on Apple's servers, then use it.
- Files: `values.md`, `rules.md`, `habits.md`, `habits-log.csv`, `decisions.md`, and folders `plans/` and `reviews/`.
- Never overwrite a file that exists. To change something, edit the lines that changed.

## The interview

A conversation, one or two questions at a time. Use their words. Skip anything they would rather not answer. It is fine to do this over more than one sitting; note where you stopped at the bottom of `values.md`.

1. **What matters most to you right now?** Family, health, work, faith, rest, learning, money, friends, home, giving back, fun. Ask them to rank their top five, and for each one: what does a good week look like for it?
2. **Roles and people.** Who depends on them, and who they want more time with.
3. **Non-negotiables.** Things that always happen or never happen: "Sunday dinner with family", "no meetings before 9", "never miss a doctor's appointment".
4. **Energy and rhythm.** When they think best, when they are tired, how much they can do in a day before it is too much, how much free time they want left open.
5. **Habits.** What they do or want to do regularly, how often, and when. Health and exercise habits stay with the trainer plugin if it is set up; note them here as "tracked in trainer" and do not track them twice.
6. **How they decide.** Ask for two or three recent choices: what the options were, what they picked, and why. Ask what they regret saying yes to, and what they wish they made time for. These become the first rules.
7. **What the assistant may decide for them**, and what they always want to decide themselves (money above an amount, anything involving family plans, health).

## values.md

```
# Values and priorities
Updated: <Weekday, Month D, YYYY>

## Ranked values
1. <Value>: <what a good week looks like for it>

## People and roles
## Non-negotiables
## Energy and rhythm
## The assistant may decide
## Always ask me
## Working notes          (what you learn over time, dated, one line each)
```

## rules.md

Decision rules, written so you can apply them without asking. Each one is a line with where it came from and how often it held:

```
# How I decide

- When <situation>, <choice>, because <value or reason>. (from: interview 2026-12-02; held 0 times; overridden 0 times)
```

Start with the rules from question 6. The `decide` and `review` skills add and adjust rules later; never add one silently.

## habits.md

```
# Habits

| Habit | How often | When | Value it serves | Tracked in |
|---|---|---|---|---|
| Read 20 minutes | daily | evening | Learning | assistant |
| Strength training | 2x a week | morning | Health | trainer |
```

Create `habits-log.csv` with the header `date,habit,status,note` (status is `done`, `skipped` or `partial`).

## Calendar

Ask once whether you may read their Google Calendar to plan around what is already there. If the Google Calendar connector is not available in this chat, say so plainly and plan from what they tell you.

## Finish

- Read back the top five values, the non-negotiables and the first rules in eight lines or fewer, and ask what to fix.
- Tell them what they can now say: "plan my day", "plan my week", "should I…", "I did my reading", "weekly review".

## Every answer

- Start with a one- or two-line answer, then short bullets. No paragraphs.
- Check today's date before you write one, and write dates with the day of the week.
- Nothing from the journal, and no passwords, account or ID numbers, in any of these files.
