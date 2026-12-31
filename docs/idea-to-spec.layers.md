# Idea-to-spec process: gates and layers

This file runs the idea through both quality gates and records layers 1 and 2. The use case and the spec are separate files.

**Idea token:** `idea-to-spec`

- **Status:** In progress
- **Current step:** 2. Idea quality gate. Later steps were drafted ahead of the gate.
- **Updated:** 2026-12-31
- **Open questions:** listed at the end of [the spec](idea-to-spec.spec.md#open-questions-discovery-session), all for George

The idea quality gate is open on three of four slots. The technical quality gate passes on the user journey. It is waiting on a schema selection and on the operating requirements.

Each item is marked **Supplied** (you said it) or **Generated** (I filled it in and it needs your confirmation).

## Initial idea (Supplied)

A layered process that takes a raw idea to a use case and then a spec.

- An idea quality gate asks follow-up questions until the layer 1 problem statement is verifiable.
- Layer 1 is the problem statement: "We believe that <user> struggles with <problem> and <solution> will help resolve it, where success will have the following measurable results <value / ROI with analytics plan to measure it>."
- A technical quality gate stays closed until layer 2 is defined, with follow-up questions that get something actionable from the submitter.
- Layer 2 is the technical requirements: the data schema and the user journey. If the submitter defers to the AI, it generates a solution and journey for the submitter to select, then does the same for the schema.
- A technical review of the journey and schema feeds a tech stack recommendation, unless the stack was already defined.
- Once the inputs pass the gates, a use case is generated in markdown: title, description, current situation, desired state, value prop, analytics plan, ROI and finance classification.
- The use case feeds a spec: user stories and what is out of scope. A discovery session with questions follows if the spec is still unclear after validation.
- Generated files are named `<idea_token>.<artifact type>.md`.
- Decisions made by a person or an AI are kept in a decision log for each project. (Added 2026-12-27)
- A person makes a go/no-go decision after the use case, the technical gate also covers access, privacy, security and performance, and a parked idea can be resumed. (Suggested by the AI and accepted 2026-12-31)

## Idea quality gate

| Slot | Content | Source | Verifiable |
|---|---|---|---|
| User | People who submit ideas, and the person who turns those ideas into use cases and specs | Generated. The idea names "the idea submitter" only. | No. No named role or count. |
| Problem | Ideas arrive without a checkable problem statement, technical detail or value estimate, so each one needs manual back-and-forth before it can be costed or built | Generated. Inferred from what the process is designed to fix. | No. No baseline and no evidence source. |
| Solution | The gated, layered process described above | Supplied | Yes |
| Results | Not stated | None | No |

**Gate result: open.** Three questions close it:

1. Who submits ideas, and roughly how many come in per month?
2. What does it take today to get from idea to use case and spec (elapsed time, rounds of clarification), and where does that number come from?
3. What measurable result defines success, by when, and who owns the measurement?

## Layer 1: problem statement (draft)

We believe that **people who submit ideas, and the person who writes those ideas up,** struggle with **turning a raw idea into something that can be valued and built, because ideas arrive without a checkable problem, technical detail or value estimate,** and **a gated, layered intake that asks follow-up questions and then generates a use case and a spec** will help resolve it, where success will have the following measurable results: **to be supplied (metric, baseline, target, timeframe, data source, owner).**

Candidate measures (Generated; pick, change or replace):

- Elapsed time from idea submitted to use case generated
- Clarification rounds per idea
- Share of submitted ideas that pass both gates
- Build-team questions raised per spec after handoff

## Technical quality gate

| Requirement | Status | Source |
|---|---|---|
| User journey | Defined | Supplied. You described it step by step. |
| Data schema | Two options below, none selected | Generated |
| Operating requirements | Proposed below, not confirmed | Generated |
| Tech stack | Recommendation below, not confirmed | Generated |

**Gate result: passes once you select a schema option and confirm the operating requirements.**

## Layer 2: user journey

Steps are Supplied unless marked.

1. The submitter shares an idea in free text.
2. The idea quality gate checks the four layer 1 slots and asks follow-up questions about the open ones.
3. The submitter answers. The completed problem statement is played back and the submitter confirms it. (Playback is Generated.)
4. The technical quality gate checks for a user journey, a data schema and the operating requirements: access, privacy, security and performance. (Operating requirements added 2026-12-31)
5. If any is missing, the gate stays closed and asks follow-up questions. If the submitter defers to the AI, it generates solution and journey options and the submitter selects one. It then generates schema options for that journey and the submitter selects one. It proposes any operating requirement the submitter can't answer, and the submitter confirms it.
6. A technical review of the chosen journey, schema and operating requirements produces a tech stack recommendation, unless the stack is already defined.
7. The use case is generated in markdown.
8. A person makes the go/no-go decision: proceed, park or drop. (Added 2026-12-31)
9. If the decision is to proceed, the spec is generated from the technical requirements and the user journey: user stories and an out-of-scope list.
10. The spec is validated. If it is still unclear, a discovery session with questions follows and the spec is updated.

**At every step:** a decision made by the submitter, another person or the AI is added to the idea's decision log when it is made. (Supplied)

**End state:** two markdown artifacts, the use case and the spec, with the layers record and the decision log behind them.

**Exceptions:**

- The stack is already defined, so step 6 records it and skips the recommendation. (Supplied)
- The submitter can't answer a gate question, so the gate stays closed and the idea is parked with its open questions listed. (Generated)
- A parked idea is resumed from the step where it stopped, and only its open questions are asked. (Added 2026-12-31)
- The go/no-go decision is to drop the idea, so the process ends and the files are kept. (Added 2026-12-31)

## Layer 2: data schema (Generated, select one)

The records are the same in both options. The options differ in where they live.

| Record | Key fields |
|---|---|
| Idea | id, idea token, submitter, raw text, date submitted, status, current step, last updated, reason, open questions, revisit trigger |
| Problem statement | idea id, user, problem, solution (or "deferred"), results, analytics plan, verified flag per slot, source per slot |
| Gate result | idea id, gate (idea or technical), status, questions asked, answers |
| User journey | idea id, actor, trigger, steps, exceptions, end state, source, selected flag |
| Data schema | idea id, records and fields, system of record, source, selected flag |
| Operating requirement | idea id, requirement id, area (access, privacy, security or performance), requirement, source |
| Technical review | idea id, findings, stack recommendation, stack source |
| Use case | idea id, the eight headings, ROI inputs, finance classification |
| Go/no-go | idea id, recommendation, decision (proceed, park or drop), reason, decided by, date |
| Spec | use case id, out-of-scope items, open questions, validation result |
| User story | spec id, story text, journey step, data touched, operating requirements, acceptance criteria |
| Decision | idea id, decision id, date, decision, reason, decided by, status, source |

**Option A: files (recommended).** Every idea's markdown files are saved directly in `docs/`, with no folder per idea. They are named `<idea_token>.<artifact type>.md`, so the idea token keeps them together. The layers file holds the status, gate results and selections. No database. This fits a conversational process whose outputs are already markdown.

**Option B: tables.** The records above become tables in a database or a work-management tool. Better for reporting across many ideas. More to build and maintain.

## Layer 2: operating requirements (Generated, confirm or change)

| ID | Area | Requirement |
|---|---|---|
| OR-1 | Access | Anyone who can open the project's `docs/` folder can read its ideas. The skill adds no access control of its own. |
| OR-2 | Access | Only a person can make the go/no-go decision. The AI recommends. |
| OR-3 | Privacy | Generated files hold only the personal details the idea needs, such as the name or role of whoever made a decision. |
| OR-4 | Security | Generated files never contain passwords, keys or other credentials. |
| OR-5 | Performance | Each round asks three questions or fewer. |

## Technical review and stack recommendation (Generated)

**Findings:**

- The journey is a conversation with two gates, one go/no-go decision and two generated documents.
- The idea requires no integrations.
- Idea volume is unknown, so the case for Option B can't be judged yet.

**Recommendation:** build it first as a reusable prompt or skill for an AI assistant, with Option A storage. Move to a hosted agent or an app with Option B only if volume or reporting needs justify it.

**Pending:** if you already have a stack in mind, it replaces this recommendation.
