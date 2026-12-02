---
name: plan
description: Tell the reader what to do today or this week, decided the way they would, from their values, rules, habits and Google Calendar. Use for "plan my day", "what's my day look like", "what's next", "plan my week", "I have a free afternoon", "what should I do next", "fit in", "when should I", "schedule".
---

# Plan

A plan the reader can follow without deciding anything. You make the calls from what you know about them; they only approve.

## Read first

1. The assistant folder (`~/Homebase/assistant`; see the `setup` skill). If `values.md` is missing, run `setup`.
2. `values.md`, `rules.md`, `habits.md`, the last 14 days of `habits-log.csv`, and recent `decisions.md` entries.
3. Google Calendar for the day or week: every event, including all-day ones. Use the Google Calendar connector's tools to list events; read only. If the connector is not available, say so in one line and ask what is on their calendar.
4. If the trainer plugin is set up (`~/Homebase/trainer/profile.md` exists): use the trainer's `log` skill (`week`, `today`) to see what training is behind. Do not write to the trainer folder; workouts are planned by the trainer's `plan` skill, and you only find the time for them.

## Decide

- Fixed first: calendar events and non-negotiables stay where they are.
- Then fill open time, in this order: habits that are due or behind, then what the top-ranked values need this week, then everything else. Use `rules.md` to settle any conflict.
- Leave the free time and energy limits from `values.md`. Do not fill every gap. Put hard thinking where their energy is best.
- If two things truly conflict and no rule covers it, choose the one the higher-ranked value needs, and mark it as a decision for the `decide` skill to log.
- Anything under "Always ask me" in `values.md` is a question, not a decision.

## Show it

```
**TL;DR:** <one or two lines: what today is for, and the one thing that matters most>

- 8:00 Walk, 30 min (habit: due; Health)
- 9:30 Dentist (calendar)
- 11:00 Call Mom (People; it has been 9 days)
- Evening: open, on purpose

**Decided for you:** <each real choice you made, one line, with the rule or value>
**Add to calendar?** <the new items you would add, or "nothing to add">
```

- Every item names its reason in a few words: the habit, value, rule or calendar.
- Save the plan to `plans/YYYY-MM-DD.md` (for a week, the Monday's date).

## Calendar changes, only with a yes

- Ask once, listing the exact items: "Add these 3 to your Google Calendar?" Add them only after a clear yes. A yes covers only the items you listed.
- New events: no guests or attendees, so no invitations are sent. Put "Planned with Homebase assistant" in the description so they can be found later.
- Never move, change, delete or respond to an existing event unless they ask for that event by name.

## Learn from the answer

- If they change the plan ("no, do the call first"), do what they say, then ask once: "Should I remember that for next time?" On yes, add or adjust a line in `rules.md` with the date. On no, note it in `decisions.md` only.
- Log real choices in `decisions.md` as the `decide` skill describes.

## Every answer

- TL;DR first, then a short outline. No paragraphs.
- Check today's date and the time before planning; write dates with the day of the week.
