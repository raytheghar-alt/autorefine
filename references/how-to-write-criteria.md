# How to Write Good Criteria

Your criteria file is your taste, made testable. This guide shows you how to write criteria that actually work — specific enough for a machine to measure, honest enough to reflect what you actually care about.

---

## The Golden Rule

**If you can't answer "pass or fail" or give it a number — rewrite the criterion.**

Bad: "It should feel professional"
Good: "No slang, no exclamation marks, no words over 3 syllables unless domain-specific"

Bad: "The hook should be strong"
Good: "First sentence must create a question in the reader's mind OR make a counterintuitive claim"

---

## Two Types of Criteria

### Type 1 — Must-Haves (MUST-HAVE section)
Binary. Pass or fail. No partial credit.
These are your non-negotiables — the floor below which no version should survive.

Examples:
- Under 50 words ✓/✗
- Mentions the target audience by name ✓/✗
- No passive voice ✓/✗
- Cites at least one real number ✓/✗
- Does not use the word "revolutionary" ✓/✗

### Type 2 — Scored Criteria (SCORED section)
Rated 1–10. These are your preferences — things that matter but have degrees.

Examples:
- **Clarity** (weight: 30%) — Can someone unfamiliar with the topic understand it in 10 seconds?
- **Conviction** (weight: 25%) — Does it sound like someone who deeply believes this?
- **Specificity** (weight: 25%) — Real names, real numbers, real claims — not generic statements
- **Pull** (weight: 20%) — Does it make you want to read the next thing?

---

## Weights

Weights tell the judge what matters more. They must add up to 100%.

If you don't assign weights → equal weight is assumed.

Start simple. Equal weights are fine. Adjust after a few runs once you see where the output is falling short.

---

## Writing Scored Criteria Well

Each scored criterion needs:
1. **A name** — what you're measuring
2. **A weight** — how much it matters
3. **A 1-line definition** — what a 10 looks like vs. a 3

Template:
```
- **[Name]** (weight: X%) — [What does a 10 look like? What does a 3 look like?]
```

Example:
```
- **Specificity** (weight: 25%) — 10 = every claim has a real example or number. 3 = vague generalities, no evidence, could apply to anything.
```

---

## Appending Corrections

After every run, if you correct something → add it here:

```
## Corrections Log
- [date] Never use "game-changing" — too overused (user correction)
- [date] Always name the specific pain, not just "the problem" (user correction)
- [date] Investor slide must mention exit strategy or comparable exits (user correction)
```

The judge loads this file fresh every run. Your corrections accumulate. The loop gets smarter.

---

## Domain Examples

### For pitch deck slides:
```
MUST-HAVE:
- Names the specific customer segment (not just "businesses")
- Contains at least one real number
- Under 40 words on the slide itself

SCORED:
- Clarity (30%) — 10 = non-expert understands in 10 sec. 3 = jargon-heavy.
- Urgency (25%) — 10 = problem feels pressing and real. 3 = "nice to solve someday."
- Specificity (25%) — 10 = named examples, real data. 3 = could be about anything.
- Hook (20%) — 10 = you want to know more. 3 = forgettable.
```

### For email subject lines:
```
MUST-HAVE:
- Under 50 characters
- No emojis
- Not a question

SCORED:
- Curiosity (40%) — 10 = you HAVE to open it. 3 = you'd skip it.
- Clarity (30%) — 10 = instantly know what it's about. 3 = confusing.
- Relevance (30%) — 10 = feels personally relevant. 3 = generic blast.
```

### For ad copy:
```
MUST-HAVE:
- Has a clear call to action
- Mentions the product name
- Under 80 words

SCORED:
- Voice (35%) — 10 = sounds like a real human. 3 = AI-written corporate speak.
- Desire (35%) — 10 = makes you want it. 3 = features without feeling.
- Clarity (30%) — 10 = zero ambiguity. 3 = you have to re-read it.
```

---

## Common Mistakes

| Mistake | Fix |
|---|---|
| "Make it engaging" | Define what engaging means for your context |
| Criteria that contradict each other | Review the full list before running |
| Too many must-haves (>6) | Ruthlessly prioritize — what's truly non-negotiable? |
| Scored criteria with no definition | Add what a 10 vs. 3 looks like |
| Never updating after corrections | Treat every correction as a new rule |
