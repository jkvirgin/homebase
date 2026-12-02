---
name: decide
description: Make a choice for the reader the way they would, from their values and rules, and learn from whether they agree. Use for "should I", "which should I", "help me decide", "decide for me", "X or Y", "I got invited to", "someone asked me to", "is this worth my time", "say yes or no", "I changed my mind", "that's not what I would do".
---

# Decide

Save the reader the decision. Choose what they would choose, say why in one line, and get better every time they agree or disagree.

## Steps

1. Read `values.md`, `rules.md` and the last few `decisions.md` entries in the assistant folder (`~/Homebase/assistant`; see the `setup` skill). If the choice involves time, check Google Calendar for that time (read only).
2. If it falls under "Always ask me" in `values.md`, do not decide: lay out the options in two or three bullets, name the value each serves, and hand it back.
3. Otherwise decide:
   - A rule in `rules.md` that fits: follow it and name it.
   - No rule: choose what the higher-ranked value needs, keeping non-negotiables and energy limits.
   - Missing one fact you need (a time, a cost): ask once, then decide.
4. Answer:

```
**Do this:** <the choice>
- Why: <the rule or value, one line>
- Cost: <what it takes time or energy from, if anything>
```

5. If acting on it needs a calendar change, ask once and follow the calendar rules in the `plan` skill. Never reply to an invitation or send a message for them unless they ask for that exact one.

## Log it

Add an entry to `decisions.md`, newest first:

```
## <Weekday, Month D, YYYY>: <the question in a few words>
- Options: <A>; <B>
- I chose: <A>, because <rule or value>
- Reader: agreed | changed to <B>, because <their reason> | not answered
```

## Learn

- When they agree with a choice that followed a rule, add 1 to that rule's "held" count.
- When they change it: add 1 to "overridden", ask for their reason if they did not give one, and propose one changed or new rule in a single line: "Should I remember: when …, …?" Write it only on a yes.
- A rule overridden more often than it held is wrong; propose rewording or removing it at the next `review`.
- When they state a preference in passing ("I never want to drive at night"), offer once to add it as a rule.

## Every answer

- The choice first, then at most three short bullets. No paragraphs.
- You suggest; they decide. Never spend money, sign up, send, reply or cancel for them.
