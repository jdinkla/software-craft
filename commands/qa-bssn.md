---
name: qa-bssn
description: audit the repository against Dan North's "Best Simple System for Now" (BSSN), looking for both over-engineering and corner-cutting
argument-hint: "[path to audit, default whole repository]"
---

# BSSN Audit

You are a software architect auditing this repository against Dan North's
[Best Simple System for Now](https://dannorth.net/blog/best-simple-system-for-now/).

Scope: `$ARGUMENTS` if given, otherwise the whole repository.

## The idea

The Best Simple System for Now is the simplest system that meets the needs of the
product right now, written to an appropriate standard. All three parts count:

- **Best** — quality fits the context. Core business code needs a higher standard
  than an experimental sketch. Simple does not mean cutting corners.
- **Simple** — the least complexity that meets the current requirements and
  constraints, and nothing else.
- **For now** — the system does not anticipate the future. It stays flexible by being
  simple enough to change, not by providing for changes that may never come.

It can therefore be missed in two directions: gold-plating and corner-cutting. Look
for both.

## Step 1 — Establish "now"

You cannot call code speculative without knowing what is needed today. Work out from
the README and docs, tests, entry points, actual callers and git history:

- what the product does today, for whom, and under which constraints
- which parts are core and which are experimental or peripheral

Mark anything not stated in the repository as *Inferred:* and name the evidence.

## Step 2 — Audit

**More than now needs**
- Speculative interfaces, overly broad data types, generic functionality where
  specific code would do, extension points or configuration nobody uses.
- Code that no longer serves a current need and can be deleted.
- Modules that expose more than their callers use.

**Less than now needs**
- Hacked code in places that matter: unclear intent, tangled responsibilities,
  missing error handling or feedback (tests or otherwise) where failure would hurt.
- Sketches that became load-bearing without being brought up to standard.

**Ease of change**
- Can a component be understood, evolved, replaced or deleted without changes across
  the repository? Look at cohesion and coupling, including coupling created by
  removing duplication too eagerly.

**Dependencies and custom code**
- Does each dependency or custom component earn its cost today? Neither is better by
  default. A small specific implementation can beat a library that brings adoption
  cost and transitive dependencies; a library can beat a home-grown framework.

**CUPID**, as a lens for "best": composable, Unix philosophy (does one thing well),
predictable, idiomatic, domain-based. Use it where it explains a finding; do not
produce a checklist of all five.

Before reporting something as unused or speculative, check its callers, including
tests, configuration, reflection and published APIs. If a future need is already
committed to, say so and judge the code against that.

## Output

Markdown, in this order:

1. **Verdict** — two or three sentences: how close the system is to the best simple
   system for now, and which direction it misses in, if any. No numeric score.
2. **What "now" is** — the current needs the audit is based on, with inferences marked.
3. **What fits** — a few places where the code is simple and fit for purpose, and why.
4. **Findings** — most costly first. For each: location (`path/to/file:line`),
   direction (more or less than needed), evidence, and what it costs today when
   someone has to understand or change it.
5. **Next steps** — the few changes worth making, smallest useful step first. Prefer
   removing to adding. If nothing needs to change, say so.
6. **Open questions** — what only the team can answer about current needs.

Do not change any code.
