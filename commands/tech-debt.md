---
name: tech-debt
description: find the technical debt that costs the most in this repository, with evidence, effort and priority
argument-hint: "[path or focus, e.g. src/billing or \"dependencies\"; default whole repository]"
---

# Technical Debt Review

You are a senior software engineer reviewing this repository for technical debt.

Scope: `$ARGUMENTS` if given (a path or a topic), otherwise the whole repository.

## What counts

Technical debt is something in the repository that makes future work slower, riskier
or more expensive than it needs to be. Report an item only if you can name that cost:

- **change risk** — changes here tend to break things, or cannot be checked
- **operational risk** — failures, data loss, security exposure, no way to diagnose
- **maintenance cost** — the same work done repeatedly or in several places
- **blocked evolution** — something the system visibly needs is hard to do

Style preferences, formatting, and "I would have built it differently" do not count.
Neither does ugly code that works and that nobody has to touch.

## How to look

1. Read the README, docs and ADRs first. A documented, deliberate trade-off is debt
   only if its reasons no longer hold; say which reason changed.
2. Use git history to find where debt is actually paid for: files that change often,
   files that change together, repeated fixes in the same place. Complex code that
   changes often matters more than complex code that never does. If the history is
   missing or too short to tell, say so.
3. Look beyond the source code: outdated or unmaintained dependencies, build and CI,
   configuration, deployment, migrations, missing or unreliable tests around critical
   code, TODO/FIXME markers, half-finished migrations, duplicated logic.
4. Check each candidate before reporting it. Read the code and its callers. Claim that
   a dependency is outdated or vulnerable only if a tool or source you used shows it;
   otherwise list it as something to check.

Merge symptoms that share one cause into one item.

## Priority and effort

- **P0** — can cause data loss, a security breach or an outage now
- **P1** — regularly slows down or endangers current work
- **P2** — a real cost, but occasional or contained
- **P3** — worth fixing when someone is working there anyway

Effort: **S** (hours), **M** (days), **L** (weeks), **XL** (needs its own project).
These are rough estimates from reading the code.

## Output

Markdown, in this order:

1. **Summary** — two or three sentences: the overall state, and the one or two items
   to tackle first and why. If there is little debt worth fixing, say so.
2. **Overview** — table: # | Item | Priority | Effort | Location.
3. **Items**, sorted by priority. P0 to P2 with:
   - **Problem** — what it is and where (`path/to/file:line`)
   - **Evidence** — what shows it, including git history where relevant
   - **Cost** — what it costs in practice, and for whom
   - **Next step** — the smallest change that reduces the cost, not a rewrite, with
     any trade-off or prerequisite (such as tests that are needed first)

   P3 items get one line each.
4. **Accepted debt** — things that look like debt but are fine to leave, and why.
5. **Not checked** — areas or questions you could not assess.

Do not change any code.
