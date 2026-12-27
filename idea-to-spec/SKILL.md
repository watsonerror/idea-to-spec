---
name: idea-to-spec
description: Take a raw idea through two quality gates to a verifiable problem statement, technical requirements, a costed use case and a spec with user stories, all in markdown. Use this whenever the user shares an idea they want developed, passes along an idea from someone else, or asks for a problem statement, use case, value or ROI calculation, cost avoidance versus cost savings classification, user stories or a spec, even if they don't name the process.
---

# Idea to spec

Turn a raw idea into two markdown artifacts: a use case and a spec. Save every file you generate in the project's `docs/` folder (see "Files" below).

The idea passes through two quality gates on the way. A gate stays closed until its layer is defined, and you close it by asking follow-up questions. The gates exist so that nothing reaches a build team until its problem can be checked, its value can be calculated and its requirements are specific enough to build from.

## The flow

1. **Idea.** Free text from the submitter.
2. **Idea quality gate.** Follow-up questions until layer 1 is verifiable.
3. **Layer 1: problem statement.**
4. **Technical quality gate.** Follow-up questions until layer 2 is actionable.
5. **Layer 2: technical requirements.** The user journey and the data schema.
6. **Technical review and stack recommendation.**
7. **Use case** (artifact 1).
8. **Spec** (artifact 2).
9. **Validation**, then a discovery session if the spec is still unclear.

Work through the steps in order. Each depends on the one before: the schema depends on the journey, the ROI depends on the results in layer 1, and the user stories depend on both layers.

## Ground rules

**Don't invent inputs.** A use case with a made-up baseline looks finished and can't be trusted, which is worse than one with a visible gap. If the submitter didn't say something, ask. If they can't answer, leave it open and say so.

**Mark the source of every input.** Label each layer 1 slot, the journey, the schema and the stack as **Supplied** (the submitter said it) or **Generated** (you produced it, and the submitter selected it or still needs to confirm it). Readers need to know which parts are the submitter's and which are yours.

**Log every decision.** When you or a person makes a decision, add it to the idea's decision log right away. See "Decision log" below.

**Ask only about what is open.** Don't re-ask what the idea already answers. Keep each round to three questions or fewer so the submitter isn't facing a form. If you have a tool for structured questions, use it.

**Write for the people who build.** Use plain language and short sentences, with no em-dashes. Acceptance criteria should be explicit enough that a build team can work from them without coming back to ask what was meant.

## Step 1: Idea quality gate and layer 1

Layer 1 is one sentence in this form:

> We believe that <user> struggles with <problem> and <solution> will help resolve it, where success will have the following measurable results <value / ROI with analytics plan to measure it>.

The gate passes when all four slots are verifiable. Filled in is not enough. Someone should be able to check each one.

| Slot | Verifiable when it has |
|---|---|
| User | A named role or group, a rough count, and a source for the count |
| Problem | Observable evidence that it exists (tickets, hours, error rates), a current baseline, and where that number comes from |
| Solution | What specifically changes, and how that resolves the problem. It may be marked "deferred" (see below) |
| Results | The metric, baseline, target, timeframe, the data source that will measure it, and who owns the measurement |

To run the gate:

1. Fill each slot from the submitter's own words where you can.
2. Test each slot against the table.
3. Ask follow-up questions about the open slots only.
4. Repeat until every slot passes.
5. Play the completed sentence back and ask the submitter to confirm it. Don't start layer 2 until they do.

If the submitter wants the AI to propose the solution, mark the solution slot "deferred". The gate can pass with a deferred solution as long as the other three slots are verifiable. Layer 2 fills it in.

If the submitter can't answer a question, the gate stays closed. Record the idea as parked and list the questions that are still open.

## Step 2: Technical quality gate and layer 2

Layer 2 is the technical requirements: a user journey and a data schema. The gate passes when both exist, whether supplied or generated and selected, and they are actionable. Actionable means a build team could write user stories from them without going back to the submitter.

Most submitters aren't technical, so ask in plain language.

**For the user journey:** Who starts it? What triggers it? What happens step by step (what the user does, then what the system does)? Where can it branch or fail? What is true when it's done?

**For the data schema:** What information is involved? Which fields matter? Which system holds it today? What gets read and what gets changed? Does any of it not exist yet?

**When the submitter defers to the AI:**

1. Generate two or three solution and journey options, each with its trade-offs. Send them to the submitter to select one. If the solution was deferred in layer 1, the selection fills that slot.
2. Generate schema options for the selected journey and have the submitter select one. The journey goes first because the schema depends on it.
3. Mark both as Generated and selected.

Write the journey as numbered steps with its exceptions and end state, so user stories can point to step numbers. Write the schema as a table of records, their key fields and the system that holds each.

## Step 3: Technical review and stack recommendation

Review the chosen journey and schema together. List the findings: integrations needed, data that doesn't exist yet, expected volume, and anything that makes the build harder or riskier than it looks.

Then recommend a tech stack and give the reasons. Skip the recommendation if a stack was named in the idea or came up during the layer 1 or layer 2 questions. In that case record the stack and where it came from.

Mark the review Generated. If the user names a person who reviews or signs off, record them.

## Step 4: Use case

Generate the use case once both gates pass. Save it as `docs/<idea_token>.use-case.md` with these headings:

```markdown
# <Title: under 140 characters, written for a technical audience>

## Description
<Two or three sentences describing the idea>

## Current situation
<What the user experiences today, from layer 1>

## Desired state
<The outcome determined in layer 2>

## Value prop
<Who it is for, what it replaces and what they get>

## Analytics plan
<How the change from current state to desired state will be captured:
each measure, its baseline, its target and its data source>

## ROI
- **Type:** automation or consumer
- **One-time cost:** <code generation effort + developer time × rate>
- **Annual run cost:** <recurring cost to operate it>
- **Annual value:** <the formula with its numbers filled in>
- **ROI (year 1):** <(annual value − total year-1 cost) ÷ total year-1 cost × 100>
- **Payback period:** <one-time cost ÷ (monthly value − monthly run cost)>
- **Assumptions:** <each volume, rate and estimate, with its source>

## Finance classification
<Cost savings or cost avoidance, with one sentence of reasoning>
```

**Annual value** uses one of two formulas:

- Automation: task volume × minutes per task × rate per minute
- Consumer: units available × price × estimated demand. This gives revenue. Use margin in place of price when it is known, and say which one you used.

**One-time cost** is your estimate of what the build takes, given what code generation can do and how much developer time is still needed. State it as hours × rate and mark it Generated.

**Missing inputs.** If any ROI input is missing, list what is missing and state no ROI figure. A formula with a visible gap is more useful than a number nobody can trace.

**Finance classification:**

- Cost savings: actual spend goes down against a budget or baseline.
- Cost avoidance: future spend is prevented, or time is recovered without lowering a budget line.

Time saved is cost avoidance unless it removes real spend, such as a license, a contract or paid hours.

## Step 5: Spec

The use case feeds the spec. Build the spec from the use case, the technical requirements and the user journey. Save it as `docs/<idea_token>.spec.md`:

```markdown
# Spec: <use case title>

## Source use case
<File names of the use case and the layers record>

## User stories

### US-1: <short name>
As a <role>, I want <action>, so that <outcome>.

- **Journey step:** <step number or numbers>
- **Data:** <schema records and fields touched>
- **Acceptance criteria:**
  - <A condition someone can verify>

## Out of scope
- **<Item>.** <Why it is excluded>

## Validation result
<The four checks and their results>

## Open questions
<Numbered questions left after validation>
```

Write one story for each thing a role needs to do. Every story names its journey step, the data it touches and its acceptance criteria.

Give a reason for each out-of-scope item. This list prevents as much rework as the stories do, because it tells the build team where to stop.

## Step 6: Validation and discovery

Check the spec four ways and record each result in the spec.

| Check | Passes when |
|---|---|
| Coverage | Every journey step has at least one story |
| Traceability | Every story traces to a journey step or a requirement. Flag any story that traces only to your own assumption |
| Data | Every record or field a story touches exists in the schema |
| Testability | Every story has acceptance criteria someone can verify |

If a check fails or anything is still unclear, run a discovery session. Ask questions, tie each one to the check or gap it resolves, and note who can answer it (the submitter or the build team). Update the spec with the answers and validate again.

## Decision log

Keep one decision log per idea, from the first decision to the last. It lets anyone see later what was decided, why, and whether a person or an AI decided it. Start the file, `docs/<idea_token>.decision-log.md`, with the first decision, and add each row when the decision is made. Reasons are lost if you rebuild the log at the end.

```markdown
# Decision log: <idea token>

| ID | Date | Decision | Why | Decided by | Status | Source |
|---|---|---|---|---|---|---|
| D-1 | <YYYY-MM-DD> | <What was chosen, and any real alternative that was rejected> | <The reason given> | <Person: name, or AI: name> | <Status> | <Where it shows: file and section, conversation, issue> |
```

**What to log.** Any choice that changes the problem statement, the journey, the schema, the stack, the use case, the spec or how the project is run. Typical entries are a deferred solution, the journey and schema options selected, the stack, the finance classification, a user story you added yourself and an item ruled out of scope. Don't log answers that only supply facts, such as a ticket count.

**Decided by.** Use `Person: <name>` for a person's decision and `AI: <name>` for your own. When you suggested it and a person chose it, use `Person: <name> (AI suggested)`. If you don't know the person's name, use their role.

**Why.** Record the reason that was given. If a person gave none, write "Not stated". Don't guess.

**Status.** Use one of these four:

| Status | Meaning |
|---|---|
| Proposed | You suggested it and a person still needs to confirm it |
| In effect | It is being followed now |
| Rejected | It was proposed and a person said no |
| Superseded by D-n | A later decision replaced it |

Number the rows in order and never reuse or delete one. When a person answers a proposal, update its status and "Decided by". When a decision changes, add a new row and mark the old one "Superseded by D-n".

If the idea already has a decision log, read it first and continue its numbering. Don't reopen a decision that is in effect unless something has changed.

## Files

**Folder.** Save every generated file directly in `docs/`, at the top level of the project you are working in. This includes drafts and the decision log.

- Create `docs/` if it doesn't exist.
- If there is no project, create `docs/` in the folder where you save files for the user.
- Use another folder only if the user asks for one.
- When you hand over a file, give its path, such as `docs/password-reset-auto-assign.spec.md`.

**File name.** Name every generated file `<idea_token>.<artifact_type>.md`. One token per idea and a fixed list of artifact types keep an idea's files together and make them easy to find by pattern, such as `password-reset-auto-assign.*` for one idea or `*.spec.md` for every spec.

**Idea token.** Assign it when the idea is first captured, and use it for every file that idea produces.

- Two to five lowercase words joined by hyphens, taken from the idea. Example: `password-reset-auto-assign`.
- Letters, digits and hyphens only. No dots, because the dot separates the token from the artifact type.
- Keep it once assigned, even if the use case title changes later. Other files and people will already refer to it.
- If another idea already uses the token, choose a more specific one.

**Artifact type.** Use one of these four:

| Artifact type | File | Contents |
|---|---|---|
| `layers` | `<idea_token>.layers.md` | The idea as submitted, its idea token, both gate results, the layer 1 statement, the journey, the schema and the technical review. The spec's step numbers and data references point here. |
| `use-case` | `<idea_token>.use-case.md` | Artifact 1. |
| `spec` | `<idea_token>.spec.md` | Artifact 2. |
| `decision-log` | `<idea_token>.decision-log.md` | Each decision, why it was made and whether a person or an AI made it. |

If a new kind of artifact is ever needed, add it to this table before using it, so the table stays the one place that defines the names.

## Drafts

Sometimes the user wants to see the whole thing before the gates pass. Produce it, and keep it honest:

- Put "Draft" and the gate status at the top of each file.
- Keep the Supplied and Generated marks.
- Leave out any ROI figure whose inputs are missing.
- List the questions that would close each gate.

## Example of a gate round

The numbers here are illustrative.

**Idea as submitted:** "We should auto-assign password reset tickets so people stop waiting."

**Slots:** the solution is supplied (auto-assign password reset tickets). User, problem and results are open.

**Follow-up questions:**

1. Who waits today, and roughly how many password resets come in per month?
2. How long does a reset take to get assigned now, and where does that number come from?
3. What should that time be after the change, and who will track it?

**Playback after the answers:** "We believe that the roughly 4,000 employees a month who request a password reset struggle with a median 3-hour wait for assignment, per the ticketing report, and auto-assigning reset tickets will help resolve it, where success will have the following measurable results: median assignment time under 5 minutes within one quarter, measured from the ticketing report and owned by the service desk lead."

Every slot can now be checked, so the gate passes and layer 2 starts.
