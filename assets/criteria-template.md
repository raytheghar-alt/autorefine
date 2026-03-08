# criteria.md — [Your Project Name]

_This file is your taste, made testable. The autorefine loop loads it every run._
_See `references/how-to-write-criteria.md` for guidance on filling this out._

---

## Settings

```
max_iterations: 5        # Stop after this many loops (default: 5, max: 7)
pass_threshold: 7.0      # Minimum score to accept a winner (default: 7.0, scale: 1-10)
versions_per_round: 3    # How many versions to generate per iteration (default: 3)
```

---

## Context

_Describe what this criteria file is for. One paragraph. The judge reads this every run._

```
This criteria file is for: [e.g., "pitch deck slides for early-stage B2B SaaS companies"]
The audience is: [e.g., "seed-stage investors with a 10-second attention span"]
The tone should be: [e.g., "confident, specific, no buzzwords"]
```

---

## MUST-HAVE (binary — pass or fail, no partial credit)

_These are your non-negotiables. Any version that fails even one is eliminated before scoring._
_Keep this list to 3–6 items. If everything is critical, nothing is._

- [ ] [Example: Under 50 words]
- [ ] [Example: Names a specific audience, not just "businesses" or "users"]
- [ ] [Example: Contains at least one real number or named source]
- [ ] [Example: No passive voice]
- [ ] [Add your own...]

---

## SCORED (rated 1–10, weighted average determines the winner)

_Define what a 10 looks like vs. a 3 for each. Weights must add up to 100%._

- **Clarity** (weight: 25%) — 10 = a stranger understands it in 10 seconds. 3 = requires context to parse.
- **Specificity** (weight: 25%) — 10 = named examples, real numbers, real claims. 3 = vague, could be about anything.
- **[Your criterion]** (weight: 25%) — 10 = [define excellent]. 3 = [define poor].
- **[Your criterion]** (weight: 25%) — 10 = [define excellent]. 3 = [define poor].

---

## Corrections Log

_Append corrections here after every run. Date them. The judge reads these._
_Format: `- [YYYY-MM-DD] What I learned / what to avoid (correction)`_

_(empty — add your first correction after your first run)_
