# Spec: Gated idea-to-spec process

## Source use case

`idea-to-spec.use-case.md`. Gates, layers, the numbered user journey and the schema are in `idea-to-spec.layers.md`. Journey step numbers below refer to that file.

**Roles:**

- **Submitter:** the person who has the idea.
- **Spec owner:** the person who runs the process and owns the two artifacts.
- **Build team:** the people who build from the spec.

## User stories

### US-1: Submit an idea

As a submitter, I want to share an idea in my own words, so that I don't need to learn a template first.

- **Journey step:** 1
- **Data:** Idea
- **Acceptance criteria:**
  - Free text is accepted with no required fields.
  - The idea is saved with the submitter and the date.
  - The idea is assigned an idea token that names all of its files (see US-14).

### US-2: Idea quality gate

As a submitter, I want follow-up questions on only the unclear parts of my idea, so that I reach a checkable problem statement quickly.

- **Journey step:** 2
- **Data:** Problem statement, Gate result
- **Acceptance criteria:**
  - Each of the four slots (user, problem, solution, results) is checked.
  - Questions are asked only for open slots.
  - The gate stays closed until every slot is verifiable, or the solution is marked "deferred" and the other three are verifiable.
  - Unanswered questions are listed with the gate result.

### US-3: Confirm the problem statement

As a submitter, I want the completed problem statement played back in the standard sentence, so that I can confirm it says what I meant.

- **Journey step:** 3
- **Data:** Problem statement
- **Acceptance criteria:**
  - The statement uses the layer 1 wording: "We believe that <user> struggles with <problem> and <solution> will help resolve it, where success will have the following measurable results <value / ROI with analytics plan to measure it>."
  - The submitter confirms or corrects it.
  - Layer 2 does not start until it is confirmed.

### US-4: Technical quality gate

As a submitter, I want to be asked for the technical requirements in plain language, so that I can give something actionable without technical training.

- **Journey step:** 4, 5
- **Data:** User journey, Data schema, Gate result
- **Acceptance criteria:**
  - The gate checks for a user journey, a data schema and the operating requirements (see US-17).
  - A missing item triggers follow-up questions.
  - The gate stays closed until all three exist, either supplied or generated and then selected or confirmed.

### US-5: Generated journey options

As a submitter who defers to the AI, I want recommended solution and journey options to choose from, so that I can pick a direction without designing one.

- **Journey step:** 5
- **Data:** User journey, Problem statement
- **Acceptance criteria:**
  - Two or three options are generated, each with its trade-offs.
  - The submitter selects one.
  - A solution slot marked "deferred" in layer 1 is filled from the selection.

### US-6: Generated schema options

As a submitter who defers to the AI, I want schema options built for the journey I chose, so that the data matches the flow.

- **Journey step:** 5
- **Data:** Data schema
- **Acceptance criteria:**
  - Schema options are generated only after a journey is selected.
  - The submitter selects one.

### US-7: Technical review and stack recommendation

As the spec owner, I want the chosen journey, schema and operating requirements reviewed and a tech stack recommended, so that the use case can be costed.

- **Journey step:** 6
- **Data:** Technical review
- **Acceptance criteria:**
  - The review lists findings against the journey, the schema and the operating requirements.
  - A stack is recommended with reasons.
  - If a stack was set in the idea or during discovery, it is recorded and no recommendation is made.

### US-8: Generate the use case

As the spec owner, I want a use case generated in markdown once both gates pass, so that there is one standard artifact to review.

- **Journey step:** 7
- **Data:** Use case
- **Acceptance criteria:**
  - It is generated only after both gates pass.
  - It has eight headings: Title (under 140 characters, for a technical audience), Description (two or three sentences), Current situation (from layer 1), Desired state (from layer 2), Value prop, Analytics plan, ROI, Finance classification.
  - The output is markdown, in a file named `<idea_token>.use-case.md`.

### US-9: ROI and finance classification

As the spec owner, I want the ROI calculated to a standard formula and classified for finance, so that use cases can be compared.

- **Journey step:** 7
- **Data:** Use case
- **Acceptance criteria:**
  - Value uses the automation formula (task volume × minutes per task × rate per minute) or the consumer formula (units available × price × estimated demand).
  - Cost separates one-time build cost from annual run cost.
  - ROI is (annual value − total year-1 cost) ÷ total year-1 cost × 100.
  - A payback period is stated.
  - Each assumption is listed with its source.
  - The classification is cost savings or cost avoidance.
  - If an input is missing, the missing inputs are listed and no ROI figure is stated.

### US-10: Generate the spec

As a build team member, I want a spec with user stories and an explicit out-of-scope list, so that I know what to build and what to leave alone.

- **Journey step:** 9
- **Data:** Spec, User story
- **Acceptance criteria:**
  - The spec is generated only after a decision to proceed (see US-16).
  - The spec is generated from the use case, the technical requirements and the user journey.
  - Each story names its journey step, the data it touches, the operating requirements that apply and its acceptance criteria.
  - Each out-of-scope item has a reason.
  - The output is markdown, in a file named `<idea_token>.spec.md`.

### US-11: Validate the spec

As the spec owner, I want the spec checked before handoff, so that gaps are caught before the build team finds them.

- **Journey step:** 10
- **Data:** Spec
- **Acceptance criteria:**
  - Coverage: every journey step has at least one story.
  - Traceability: every story traces to a journey step or a requirement.
  - Data: every record or field a story touches exists in the schema.
  - Operating requirements: each one appears as an acceptance criterion on at least one story.
  - Testability: every story has acceptance criteria someone can verify.
  - Each failed check is listed under open questions.

### US-12: Discovery session

As the spec owner, I want a discovery session with questions when validation leaves the spec unclear, so that the open points get resolved.

- **Journey step:** 10
- **Data:** Spec, Gate result
- **Acceptance criteria:**
  - It is triggered only by a failed validation check.
  - Each question maps to a failed check.
  - Answers update the spec, and validation runs again.

### US-13: Record what was supplied and what was generated

As a reader of the use case or the spec, I want each input marked as supplied or generated, so that I know what the submitter actually said.

- **Journey step:** 3, 5, 6
- **Data:** source fields on Problem statement, User journey, Data schema, Operating requirement, Technical review
- **Acceptance criteria:**
  - Every layer 1 slot, the journey, the schema, each operating requirement and the stack carry a source marker.
  - The markers appear in both artifacts.

This story is Generated. You did not ask for it. Remove it if you don't want it.

### US-14: Name every generated file by one rule

As the spec owner, I want every generated file named `<idea_token>.<artifact_type>.md`, so that an idea's files stay together and can be found by pattern.

- **Journey step:** 1, 7, 9
- **Data:** Idea, Use case, Spec, Decision
- **Acceptance criteria:**
  - Every file the process generates is named `<idea_token>.<artifact_type>.md`.
  - Every file is saved directly in `docs/`, at the top level of the project the process is used in. Ideas don't get folders of their own. The folder is created if it doesn't exist. Another folder is used only if the user asks for one.
  - The idea token is two to five lowercase words joined by hyphens. It uses letters, digits and hyphens only, with no dots.
  - The token is assigned when the idea is first captured, is unique to that idea and does not change afterwards.
  - The artifact type is one of `layers`, `use-case`, `spec` or `decision-log`.
  - One idea produces `<idea_token>.layers.md`, `<idea_token>.use-case.md`, `<idea_token>.spec.md` and `<idea_token>.decision-log.md`.
  - A new artifact type is added to the list before any file uses it.

### US-15: Keep a decision log

As the spec owner, I want every decision logged with who made it, whether a person or an AI, so that anyone can see later what was decided and why.

- **Journey step:** 1 to 10
- **Data:** Decision
- **Acceptance criteria:**
  - Each idea has one decision log, in a file named `<idea_token>.decision-log.md`. It is created with the first decision.
  - A decision is logged when a choice changes the problem statement, the journey, the schema, the stack, the use case, the spec or how the project is run. The go/no-go, parking and resuming are logged too. Answers to gate questions that only supply facts are not logged.
  - The row is added when the decision is made, not reconstructed at the end.
  - Each row has an ID, date, decision, reason, who decided, status and source.
  - IDs run D-1, D-2 and so on, and are never reused.
  - "Decided by" reads `Person: <name>` or `AI: <name>`. When an AI suggested it and a person chose it, it reads `Person: <name> (AI suggested)`.
  - The status is Proposed, In effect, Rejected or Superseded by D-n.
  - An AI choice that needs a person's confirmation is Proposed until that person answers.
  - If no reason was given, the row says "Not stated".
  - Rows are never deleted. A changed decision gets a new row, and the old row is marked "Superseded by D-n".

### US-16: Make a go/no-go decision

As the person who approves the time or money, I want to decide on an idea once I've seen its use case, so that nobody writes a spec for an idea that isn't worth building.

- **Journey step:** 8
- **Data:** Go/no-go, Use case, Decision
- **Operating requirements:** OR-2
- **Acceptance criteria:**
  - The process stops after the use case and asks a named person or role for the decision.
  - The summary shows the ROI and payback period or the missing inputs, the weakest assumption with its year-1 break-even figure, the biggest risk and a recommendation with its reason.
  - The choices are proceed, park or drop.
  - The AI recommends and never makes the decision.
  - The spec is written only after a decision to proceed. A draft the user asks for is the exception, and it says the decision is still open.
  - If there is no ROI figure, the person is told so before deciding, and the log says so.
  - The decision and its reason are in the decision log.

### US-17: Ask about access, privacy, security and performance

As a build team member, I want the access, privacy, security and performance requirements settled before the spec is written, so that I don't have to guess them or add them late.

- **Journey step:** 4, 5
- **Data:** Operating requirement, Gate result
- **Operating requirements:** OR-3, OR-4, OR-5
- **Acceptance criteria:**
  - The technical quality gate stays closed until all four areas are answered. "Doesn't apply" counts only with a reason.
  - Questions are in plain language, cover only what the idea, journey and schema don't already answer, and stay at three or fewer per round.
  - The AI can propose an answer, marked Generated, for the submitter to confirm.
  - The AI doesn't propose which laws, contracts or policies apply, or whether information is sensitive when that is in doubt. It asks who can answer.
  - A step or record that an answer needs is added to the journey or the schema.
  - Each requirement has a number, and each one appears as an acceptance criterion on at least one story in the generated spec.
  - Generated files contain no passwords, keys or other credentials, and only the personal details the idea needs.

### US-18: Park and resume an idea

As the spec owner, I want a parked idea to record where it stopped and what it is waiting for, so that anyone can pick it up later without repeating work.

- **Journey step:** 1 to 10
- **Data:** Idea, Gate result, Decision
- **Operating requirements:** OR-1
- **Acceptance criteria:**
  - The layers file is created when the idea is captured and saved after every round of answers.
  - The layers file starts with the status, current step, date updated and open questions, each with who can answer it. A parked idea also has a reason and a revisit date or event.
  - The status is In progress, Parked, Dropped or Spec complete.
  - Searching `docs/*.layers.md` for `**Status:** Parked` finds every parked idea.
  - Resuming starts with a recap and a check for figures that have changed. Only open questions are asked, and work continues from the step where it stopped.
  - If an ROI input changed after a go/no-go, the use case is updated and the decision is asked for again.
  - A dropped idea keeps its files. A new idea that matches it is pointed out, with the reason it was dropped.
  - Parking, resuming and dropping are in the decision log.

## Out of scope

- **Building or generating code from the spec.** The process ends at a validated spec.
- **Approving or funding use cases, or ranking them against each other.** The process recommends, then asks a person for the go/no-go and records it. It doesn't decide.
- **Measuring realized value after delivery.** The analytics plan says how to measure. Running it is separate work.
- **Integrations with ticketing, portfolio or source-control tools.** The idea requires none. Revisit once the stack is set.
- **Delivery schedules and staffing.** The ROI covers build cost only.

## Validation result

| Check | Result |
|---|---|
| Coverage | Pass. Journey steps 1 to 10 each have a story. US-15 and US-18 apply at every step. |
| Traceability | Pass, with one flag. US-13 traces to an assumption I made, not to something you said. |
| Data | Pass against the generated records. Provisional until you select a schema option. |
| Operating requirements | Pass. OR-1 to OR-5 each appear on a story. Provisional until you confirm them. |
| Testability | Pass. Every story has acceptance criteria. |

The spec is still unclear in eight places, so a discovery session is needed.

## Open questions (discovery session)

Questions 1 to 3 close the idea quality gate. Questions 5 and 8 close the technical quality gate.

1. Who submits ideas, and roughly how many come in per month?
2. What does it take today to get from idea to use case and spec (elapsed time, rounds of clarification), and where does that number come from?
3. What measurable result defines success, by when, and who owns the measurement?
4. Is a tech stack already set, or do you accept the recommendation (prompt or skill with file storage)?
5. Schema: Option A (files in `docs/`) or Option B (tables)?
6. Who performs the technical review: the AI, a person, or the AI with a person signing off?
7. Who attends the discovery session: the submitter, the build team, or both?
8. Do you confirm the operating requirements for this process (OR-1 to OR-5 in the layers file)?
