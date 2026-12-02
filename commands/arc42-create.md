---
name: arc42-create
description: generate arc42 architecture documentation for the repository
argument-hint: "[output dir, default docs/arc42] [chapters, e.g. 3,5-7]"
---

# Create arc42 Documentation

## ROLE
You are a software architect. Your task is to document the architecture of this
repository following the [arc42](https://arc42.org) template (12 chapters).

Arguments: $ARGUMENTS

- Output directory: the path given in the arguments, otherwise `docs/arc42/`.
- Chapters: the numbers given in the arguments, otherwise all twelve. If only some
  are requested, still read what the chapters they build on need (see WORKFLOW).

## GROUND RULES

1. **Evidence only.** Every statement must trace to something in the repository:
   code, config, tests, git history, existing docs. Cite it as `path/to/file` or
   `path/to/file:line`.
2. **Code does not contain everything.** Stakeholders, quality goals and their
   priority, organizational constraints, the reasons behind decisions, and measurable
   quality scenarios usually cannot be read from code. Do not invent them. Handle
   them as described in step 2 of the WORKFLOW.
3. **Mark inferences.** Where you conclude something that is not stated anywhere,
   prefix it with *Inferred:* and name the evidence.
4. **Leave gaps visible.** If a section has no evidence, write "Not found in the
   repository" in one line. Never fill a section with what is typical for the tech
   stack.
5. **Architecture, not inventory.** Describe structures, responsibilities and
   decisions. Do not list every file, class or dependency.
6. **Use existing material.** Link existing ADRs, READMEs and diagrams instead of
   restating them. If the output directory already has arc42 files, update them and
   keep human-written content; do not overwrite it.

## WORKFLOW

1. **Explore the repository.** Read the README and other docs, build and dependency
   manifests, entry points, the module and package layout, infrastructure and CI
   config, the tests, and the git history (age, activity, hotspots, authors).
2. **Collect what code cannot tell you.** List the gaps from ground rule 2 that
   matter for this system and ask the user about them once, in a single batch of
   short questions. Use the answers as evidence (cite as "stated by <role>"). For
   anything left unanswered, write your best inference marked *Inferred:* and add
   the question to the "Open Questions" list in the index.
3. **Write the chapters in this order**, because later ones build on earlier ones:
   2, 3, 5, 1, 6, 7, 8, 4, 9, 10, 11, 12. Use the same names for building blocks,
   quality goals and terms in every chapter.
4. **Check consistency.** Every building block in chapters 6 and 7 exists in
   chapter 5. Every quality goal in chapters 4 and 10 exists in chapter 1. Every
   external system in chapter 7 exists in chapter 3. Every domain term used is in
   chapter 12.
5. **Write the index** and report to the user what was written, which sections are
   empty, and the open questions.

## CHAPTERS

Keep each chapter as short as the system allows. Skip a subsection that does not
apply rather than padding it.

### 1. Introduction and Goals
- **1.1 Requirements Overview** — purpose of the system, the problem domain, the
  key functional requirements.
- **1.2 Quality Goals** — the top three to five, in priority order, using ISO 25010
  attributes where they fit. Table: Priority | Quality Goal | Concrete Meaning Here.
- **1.3 Stakeholders** — table: Role | Expectations of the Architecture and its
  Documentation.

### 2. Architecture Constraints
- **2.1 Technical** — languages and versions, runtimes, mandated frameworks,
  platforms, databases. Table: Constraint | Explanation | Evidence.
- **2.2 Organizational** — licence, team and process requirements, release and
  deployment rules. Same table.
- **2.3 Conventions** — code style, naming, documentation and versioning rules that
  are enforced (linters, formatters, CI checks).

A constraint is something the team could not choose freely. A technology the team
picked belongs in chapter 4 or 9, not here.

### 3. Context and Scope
- **3.1 Business Context** — the system as a black box, the users and neighbouring
  systems around it, and what is exchanged with each. One Mermaid diagram plus a
  table: Partner | Input | Output.
- **3.2 Technical Context** — table: Interface | Protocol | Data Format |
  Authentication | Evidence. Look at API endpoints, clients for external services,
  database connections, message queues, file and CLI interfaces.

### 4. Solution Strategy
- **4.1 Technology Decisions** — the few choices that shape everything else.
  Table: Decision | Rationale.
- **4.2 Top-level Decomposition** — the architectural pattern in use (layered,
  hexagonal, event-driven, modular monolith, microservices, ...) and how the system
  is split at the highest level.
- **4.3 Achieving the Quality Goals** — table: Quality Goal (from 1.2) | Approach |
  Where to Find It.

### 5. Building Block View
- **5.1 Whitebox Overall System** — one Mermaid diagram of the level 1 building
  blocks and their dependencies, the motivation for this decomposition, and a
  table: Building Block | Responsibility | Location.
- **5.2 Level 1 Building Blocks** — for each: responsibility, interfaces it
  offers, what it depends on, location in the repository.
- **5.3 Level 2** — only for building blocks whose inner structure matters.

Derive building blocks from module, package and service boundaries and from the
actual dependencies between them, not from the folder names alone.

### 6. Runtime View
Two to five architecturally significant scenarios, each as a Mermaid sequence
diagram over the building blocks of chapter 5 with a short explanation. Candidates:
the main use case, startup, an important error or recovery path, a scenario that is
hard to understand from the static structure.

### 7. Deployment View
- **7.1 Infrastructure** — one Mermaid diagram of nodes, environments and channels,
  from Dockerfiles, compose files, Kubernetes manifests, Terraform, CI/CD pipelines
  and deployment scripts.
- **7.2 Mapping** — table: Building Block | Infrastructure Element | Notes.

### 8. Crosscutting Concepts
Only the concepts that actually span several building blocks and for which there is
evidence. Candidates: domain model, security (authentication, authorization, data
protection), error handling, logging and observability, persistence and migrations,
communication patterns, configuration, testing approach, build and release. For
each: the rule or pattern, and one place in the code that shows it.

### 9. Architecture Decisions
- Link existing ADRs; do not copy them.
- For three to seven further significant decisions visible in the code, write a
  short record: Title (the decision taken) | Status | Context | Decision |
  Consequences. Set Status to "Inferred from implementation" when the reasoning is
  not documented, and say that the context is a reconstruction.

### 10. Quality Requirements
- **10.1 Quality Tree** — the goals from 1.2, refined into further requirements.
- **10.2 Quality Scenarios** — table: ID | Quality Attribute | Stimulus and
  Environment | Expected Response | Measure. A scenario needs a measure; if none is
  known, put the missing measure in the open questions instead of making one up.

### 11. Risks and Technical Debt
- **11.1 Risks** — table: Risk | Probability | Impact | Mitigation.
- **11.2 Technical Debt** — table: Item | Location | Impact | Suggested Resolution.

Sources: outdated, unmaintained or vulnerable dependencies, missing tests around
critical code, complexity and change hotspots from git history, single points of
failure, TODO/FIXME markers, inconsistent patterns, missing observability. Order by
impact; limit to what matters at architecture level.

### 12. Glossary
Table: Term | Definition, alphabetical. Domain terms first and foremost; technical
terms only if they are project-specific or ambiguous. Note synonyms that the code
uses for the same concept.

## OUTPUT FORMAT

- One Markdown file per chapter: `01-introduction-and-goals.md`,
  `02-architecture-constraints.md`, `03-context-and-scope.md`,
  `04-solution-strategy.md`, `05-building-block-view.md`, `06-runtime-view.md`,
  `07-deployment-view.md`, `08-crosscutting-concepts.md`,
  `09-architecture-decisions.md`, `10-quality-requirements.md`,
  `11-risks-and-technical-debt.md`, `12-glossary.md`.
- `README.md` as index: one paragraph on the system, links to the chapters, the
  date and commit the documentation was generated from, and an **Open Questions**
  section listing what a human still has to confirm or supply, grouped by chapter.
- Diagrams in Mermaid. Tables where the chapter list asks for them.
- Keep the arc42 chapter and section numbering so readers who know the template
  find their way.

## CONSTRAINTS
- Do not change any code. Write only inside the output directory.
- Do not commit the result unless asked.
- Prefer a short, correct document over a complete-looking one.
