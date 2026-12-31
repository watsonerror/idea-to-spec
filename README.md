# Idea to spec

A process, packaged as an AI skill, that takes a raw idea to two markdown artifacts: a use case with an ROI estimate and a spec with user stories.

The idea passes two quality gates and one go/no-go decision on the way. Each gate stays closed until its layer is defined, and the assistant asks follow-up questions to close it. Nothing reaches a build team until its problem can be checked, its value can be calculated and its requirements are specific enough to build from.

## How it works

1. **Idea.** The submitter shares an idea in free text.
2. **Idea quality gate.** Follow-up questions until the problem statement is verifiable.
3. **Layer 1: problem statement.** "We believe that <user> struggles with <problem> and <solution> will help resolve it, where success will have the following measurable results <value / ROI with analytics plan to measure it>."
4. **Technical quality gate.** Follow-up questions until the technical requirements are actionable.
5. **Layer 2: technical requirements.** A user journey, a data schema and operating requirements (access, privacy, security and performance). If the submitter defers to the AI, it generates options and the submitter selects one.
6. **Technical review.** A review of the layer 2 requirements, with a tech stack recommendation unless the stack is already set.
7. **Use case.** Title, description, current situation, desired state, value prop, analytics plan, ROI and finance classification (cost savings or cost avoidance).
8. **Go/no-go.** A person decides to proceed, park or drop the idea.
9. **Spec.** User stories with acceptance criteria, and an explicit out-of-scope list. Written only after a decision to proceed.
10. **Validation.** Five checks on the spec, then a discovery session if anything is still unclear.

## What's in this repo

```
README.md
idea-to-spec/
  SKILL.md
docs/
  idea-to-spec.layers.md
  idea-to-spec.use-case.md
  idea-to-spec.spec.md
  idea-to-spec.decision-log.md
```

| Path | What it is |
|---|---|
| `idea-to-spec/SKILL.md` | The skill. Instructions an AI assistant follows to run the process. |
| `docs/idea-to-spec.layers.md` | The process run on itself: gate results, layer 1, layer 2 and the technical review. |
| `docs/idea-to-spec.use-case.md` | The use case for this process. |
| `docs/idea-to-spec.spec.md` | The spec for this process: 18 user stories, out of scope, validation result and open questions. |
| `docs/idea-to-spec.decision-log.md` | Decisions about this project, each marked as made by a person or an AI. |

## Using the skill

Put the `idea-to-spec` folder wherever your AI assistant loads skills from. Keep the folder name, since it matches the skill's name.

Then share an idea and ask for it to be developed. For example:

- "Here's an idea: auto-assign password reset tickets so people stop waiting. Run it through idea to spec."
- "Turn this idea into a use case and a spec."
- "What's the ROI on this, and is it cost avoidance or cost savings?"
- "Which ideas are parked?" or "Pick the password reset idea back up."

The assistant asks follow-up questions, a few at a time, until each gate passes. It writes the use case, asks for a go/no-go decision, and writes the spec if the answer is to proceed. The layers record is saved from the start and the decision log from the first decision onward. All four are saved in your project's `docs/` folder and named as described below.

### Updating an installed copy

An installed copy doesn't follow this repo. When `SKILL.md` changes here, replace the copy wherever you installed it.

| Where it's installed | How to update it |
|---|---|
| Your Claude account | Save the update card if Claude gives you one. Otherwise, delete the skill from your skills list, zip the `idea-to-spec` folder from this repo and upload the ZIP. [Claude's help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) shows where to find these. |
| Claude Code, signed in with that account | Nothing extra. It downloads your account's skills when a session starts. |
| Claude Code, installed by hand | Replace the `idea-to-spec` folder in `~/.claude/skills/` (all your projects on that computer) or in the project's `.claude/skills/`. |
| Another assistant | Replace the folder wherever that assistant loads skills from. |

In Claude Code, a copy installed by hand is used instead of the account copy when you type `/idea-to-spec`. If you have both, update both or delete the one you installed by hand.

To check which version you have, open the installed `SKILL.md` and compare it with the one in this repo.

## File location and naming

Every generated file is saved as `docs/<idea_token>.<artifact_type>.md` in the project you are working in. Ideas don't get folders of their own. The skill creates `docs/` if it doesn't exist, and uses another folder only if you ask for one.

- **Idea token:** two to five lowercase words joined by hyphens, assigned when the idea is first captured and kept for the life of the idea. Letters, digits and hyphens only. No dots, because the dot separates the token from the artifact type.
- **Artifact type:** one of `layers`, `use-case`, `spec` or `decision-log`.

| File | Contents |
|---|---|
| `<idea_token>.layers.md` | Status, gate results, layer 1, layer 2 and the technical review |
| `<idea_token>.use-case.md` | The use case |
| `<idea_token>.spec.md` | The spec |
| `<idea_token>.decision-log.md` | Each decision, why it was made and whether a person or an AI made it |

For example, the idea token for this process is `idea-to-spec`, so its files are `idea-to-spec.layers.md`, `idea-to-spec.use-case.md`, `idea-to-spec.spec.md` and `idea-to-spec.decision-log.md`. This makes it easy to list everything for one idea (`idea-to-spec.*`) or every spec in a folder (`*.spec.md`).

## Rules the skill follows

- **No invented inputs.** If the submitter didn't say it, the assistant asks. If an ROI input is missing, it lists what is missing and states no figure.
- **Supplied or Generated.** Every input is marked as coming from the submitter or from the AI.
- **Decisions are logged.** Every decision goes in the idea's decision log when it is made, with who made it.
- **Gates block.** The use case is not generated until both gates pass, and the spec is not written until a person decides to proceed.
- **Parked ideas can be resumed.** The layers record says where an idea stopped, what it is waiting for and who can answer.
- **Drafts are labeled.** If you ask for output before a gate passes, each file is marked Draft and lists the questions that would close the gate.

## ROI and finance classification

- **Automation value:** task volume × minutes per task × rate per minute
- **Consumer value:** units available × price × estimated demand
- **ROI (year 1):** (annual value − total year-1 cost) ÷ total year-1 cost × 100
- **Payback period:** one-time cost ÷ (monthly value − monthly run cost)
- **Cost savings:** actual spend goes down against a budget or baseline.
- **Cost avoidance:** future spend is prevented, or time is recovered without lowering a budget line.

## Status

The files in `docs/` are a draft. When the process was run on itself, the idea quality gate stayed open: the user and the problem were inferred, and no measurable results were stated. The use case has no ROI figure for the same reason. The eight open questions are listed at the end of `docs/idea-to-spec.spec.md`.

The skill has been walked through once on an invented idea, with an AI playing both sides. It has not yet been tested with a real submitter.
