# autorefine — Rules of the Loop

These rules came from first principles, studying how Karpathy's autoresearch loop works, and understanding what breaks when humans try to automate quality judgment.

---

## The 5 Things Every Loop Needs

Before running autorefine on anything, make sure all 5 are defined:

| # | Thing | What it means | Example |
|---|---|---|---|
| 1 | **Actor** | Who generates the content | Claude (this agent) |
| 2 | **Task** | What specifically to produce | "Write the Problem slide" |
| 3 | **Metric** | How to know if it got better | Score ≥ 7.0 on criteria.md |
| 4 | **Memory** | What to keep between iterations | criteria.md + iteration log |
| 5 | **Loop** | How many times to repeat | Max 5 iterations (default) |

If any of these are undefined, stop and ask. Don't guess.

---

## Do's — What Makes the Loop Work

**✅ Separate generation from judgment**
The agent that writes should not be the same pass that scores. It's like asking someone to grade their own exam. Use a second evaluation step, even if it's the same model — give it a different role and no memory of what it just wrote.

**✅ Checklist before scoring**
Binary must-haves (yes/no) are faster and cleaner than scored criteria. Always filter on these first. If a version fails a must-have, it doesn't get scored — you save time and keep signal clean.

**✅ Start each iteration from the winner**
Never start from scratch after iteration 1. The winner carries forward. You're climbing a hill, not resetting to base camp each time.

**✅ Log everything**
Every version, every score, every reasoning note. Losing versions aren't trash — they show you the shape of what doesn't work, which is half the signal.

**✅ Update criteria.md after every human correction**
When the user says "this isn't right because X" — that's a new criterion. Append it immediately. The judge gets smarter one correction at a time.

**✅ Give the judge explicit reasoning instructions**
Don't just ask for a score. Ask: "What specifically made this fail? What would make it a 9?" The `improvement_notes` field feeds directly into the next generation.

**✅ Keep the task tight**
One slide. One headline. One paragraph. The tighter the scope, the cleaner the feedback loop. A whole pitch deck is too broad — break it into slides, run a loop on each.

---

## Don'ts — What Breaks the Loop

**❌ Vague criteria**
"Make it good" is not a criterion. "Under 40 words, no passive voice, cites a specific number" is a criterion. If you can't test it with yes/no or a score, rewrite it.

**❌ More than 7 iterations without a human checkpoint**
After 7 loops with no winner, something is wrong — either the criteria are impossible, the brief is unclear, or the task is too broad. Stop and ask the user.

**❌ Same agent judging its own output in the same turn**
Allowed: generate → wait → judge (different role/step)
Not allowed: "write this and also rate it right now"

**❌ Skipping the checklist to save time**
The checklist is the floor. A version that fails a must-have should never be presented as the winner, no matter how high it scores on the rubric. Speed is not worth correctness.

**❌ Hardcoding taste into the skill**
This skill has zero opinions. Taste lives in `criteria.md`, owned by the user. Never bake personal preferences into the loop logic — that defeats the whole design.

**❌ Presenting multiple versions as the output**
The loop's job is to find the winner. Don't hand the user 3 options and ask them to pick — that's not refinement, that's generation. One winner, with the log available if they want to see the work.

**❌ Treating all criteria as equal weight**
Some things matter more than others. Weighted scoring exists for a reason. Ask the user to assign weights in `criteria.md` or default to equal weight — but be explicit about it.

---

## The Judge's Role — Explained Simply

The judge is not a critic. It's a measurement instrument.

Its job:
1. Read the content
2. Read the criteria
3. Score each criterion honestly
4. Explain *why* it scored that way
5. Tell the generator what would make it a 9

It has no stake in the outcome. It doesn't care who wrote the content. It just measures.

The better the criteria, the better the judge. The judge is only as smart as what you tell it to look for.

---

## How the Taste File Grows

```
Day 1:  criteria.md has 5 basic rules
Run 1:  User says "I hate this word, never use it"
        → Appended: "Avoid [word] — user preference (Mar 8)"
Run 3:  User says "market slide needs a source"
        → Appended: "Market size must cite a named source — user correction (Mar 10)"
Day 30: criteria.md has 23 rules
        The judge now sounds like the user
```

This is the compounding effect. Each correction is worth more than the last because it builds on everything before it.

---

## Iteration Budget

| Iterations | Status |
|---|---|
| 1–3 | Normal — most content resolves here |
| 4–5 | The task might be harder than expected — check criteria clarity |
| 6–7 | Warning zone — something is off |
| 7+ | Stop. Human checkpoint required. |

Default max: **5 iterations**. User can override in `criteria.md`.
