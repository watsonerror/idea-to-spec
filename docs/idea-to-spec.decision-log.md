# Decision log: idea-to-spec

Decisions about this project, whether a person or an AI made them. The rules for keeping this log are in [US-15](idea-to-spec.spec.md#us-15-keep-a-decision-log) of the spec.

| ID | Date | Decision | Why | Decided by | Status | Source |
|---|---|---|---|---|---|---|
| D-1 | 2026-12-27 | An idea must pass two quality gates before a use case is generated. | Nothing should reach a build team until its problem can be checked, its value calculated and its requirements built from. | Person: George | In effect | [Initial idea](idea-to-spec.layers.md#initial-idea-supplied) |
| D-2 | 2026-12-27 | Generated files are named `<idea_token>.<artifact_type>.md`. | An idea's files stay together and can be found by pattern. | Person: George | In effect | [US-14](idea-to-spec.spec.md#us-14-name-every-generated-file-by-one-rule) |
| D-3 | 2026-12-27 | Build the process first as a reusable prompt or skill, not a hosted agent or app. | It is a conversation that produces two documents, and it needs no integrations. | AI: assistant that drafted the spec | Proposed (open question 4) | [Technical review](idea-to-spec.layers.md#technical-review-and-stack-recommendation-generated) |
| D-4 | 2026-12-27 | Store each idea as files in its own folder (Option A), not in database tables. | The outputs are already markdown, and tables are more to build and maintain. | AI: assistant that drafted the spec | Superseded by D-16 and D-17 | [Data schema](idea-to-spec.layers.md#layer-2-data-schema-generated-select-one) |
| D-5 | 2026-12-27 | Add US-13, which marks each input as supplied or generated. | Readers can tell what the submitter actually said. | AI: assistant that drafted the spec | Proposed | [US-13](idea-to-spec.spec.md#us-13-record-what-was-supplied-and-what-was-generated) |
| D-6 | 2026-12-27 | Create one GitHub issue per user story. | Not stated. | Person: George | In effect | [Issues 1 to 14](https://github.com/watsonerror/idea-to-spec/issues) |
| D-7 | 2026-12-27 | The spec is the source of truth for user stories. The issues are copies, so a story changes in the spec first. | The issues do not sync with the spec. | AI: Claude | In effect | [Issue 1](https://github.com/watsonerror/idea-to-spec/issues/1) |
| D-8 | 2026-12-27 | Keep a log in `docs/` of decisions made by an AI or a person. | Not stated. | Person: George | In effect | This file |
| D-9 | 2026-12-27 | The skill keeps a decision log in the same way for every later project, and the spec says how. | Not stated. | Person: George | In effect | [US-15](idea-to-spec.spec.md#us-15-keep-a-decision-log) |
| D-10 | 2026-12-27 | Make `decision-log` a fourth artifact type, so each idea has one log named `<idea_token>.decision-log.md`. The alternative was a section in the layers file. | The log follows the naming rule in D-2 and can keep growing after the spec is finished. | AI: Claude | In effect | [US-14](idea-to-spec.spec.md#us-14-name-every-generated-file-by-one-rule) |
| D-11 | 2026-12-27 | The skill saves every generated file in the project's `docs/` folder. | Not stated. George reported that a run did not put its files in `docs/`. | Person: George | In effect | [US-14](idea-to-spec.spec.md#us-14-name-every-generated-file-by-one-rule) |
| D-12 | 2026-12-31 | A person makes a go/no-go decision (proceed, park or drop) after the use case and before the spec. | An idea with a poor ROI went straight on to a full spec. | Person: George (AI suggested) | In effect | [US-16](idea-to-spec.spec.md#us-16-make-a-gono-go-decision) |
| D-13 | 2026-12-31 | The technical quality gate also requires access, privacy, security and performance requirements. | A spec could pass without any of these. | Person: George (AI suggested) | In effect | [US-17](idea-to-spec.spec.md#us-17-ask-about-access-privacy-security-and-performance) |
| D-14 | 2026-12-31 | Parked ideas can be resumed. | The skill said to record an idea as parked, but not where or how to pick it up again. | Person: George (AI suggested) | In effect | [US-18](idea-to-spec.spec.md#us-18-park-and-resume-an-idea) |
| D-15 | 2026-12-31 | Keep an idea's status at the top of its layers file. Rejected: a fifth artifact type, or one list of parked ideas. | The answers are already in that file, and a separate list could fall out of date. | AI: Claude | In effect | [US-18](idea-to-spec.spec.md#us-18-park-and-resume-an-idea) |
| D-16 | 2026-12-31 | Save every idea's files directly in `docs/`. Rejected: a folder per idea. | The skill, spec and README already worked this way. | Person: George (AI suggested) | In effect | [US-14](idea-to-spec.spec.md#us-14-name-every-generated-file-by-one-rule) |
| D-17 | 2026-12-31 | Store ideas as files (Option A), not in database tables (Option B). Carried over from D-4 without the folder rule. | The outputs are already markdown, and tables are more to build and maintain. | AI: Claude | Proposed (open question 5) | [Data schema](idea-to-spec.layers.md#layer-2-data-schema-generated-select-one) |

D-1 to D-5 were added from the existing docs. Their date is the day those docs were committed, so the decisions may be older.

## Adding a decision

Add a row when a choice changes what gets built, how the process works or how the project is run. Whoever makes the decision adds it, in the same commit as the change where there is one.

- **ID:** the next number. Never reuse one.
- **Date:** the day the decision was made, as YYYY-MM-DD.
- **Decision:** what was chosen, and what was rejected if there was a real alternative.
- **Why:** the reason given at the time. If none was given, write "Not stated". Don't guess.
- **Decided by:** `Person: <name>` or `AI: <name>`. If an AI suggested it and a person chose it, write `Person: <name> (AI suggested)`.
- **Status:** one of the values below.
- **Source:** a link to the file, issue or pull request that shows it.

| Status | Meaning |
|---|---|
| Proposed | Suggested, and waiting for a person to confirm it |
| In effect | Being followed now. An AI decision can be in effect without a person having confirmed it |
| Rejected | Proposed, and a person said no |
| Superseded by D-n | Replaced by a later decision |

Don't delete or rewrite old rows. When a person confirms or rejects a proposal, update its status and "Decided by". When a decision changes, add a new row and mark the old one "Superseded by D-n".
