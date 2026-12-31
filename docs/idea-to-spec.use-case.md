# Gated idea-to-spec process: quality-gated intake that turns a raw idea into a costed use case and a validated spec

> Draft. The idea quality gate is still open, so the current situation and the ROI inputs are unconfirmed. Items marked Generated need your confirmation.

## Description

A conversational intake process that takes a raw idea through two quality gates. It asks follow-up questions until the problem statement and technical requirements are checkable. It then generates a use case with an ROI estimate and, once a person decides to proceed, a spec with user stories.

## Current situation

Generated from layer 1, not yet confirmed. Ideas arrive as free text with no checkable problem statement, technical detail or value estimate. Someone has to chase the submitter for the missing pieces before the idea can be costed, classified or built. No baseline has been supplied.

## Desired state

From layer 2. A submitter shares an idea and answers targeted follow-up questions. The process returns a use case with value, ROI and finance classification. A person then decides to proceed, park or drop the idea. If they proceed, the process returns a spec with user stories and an out-of-scope list. Where the submitter defers to the AI, it generates journey and schema options and the submitter selects one.

## Value prop

For people who submit ideas and the person who writes them up, the process replaces open-ended back-and-forth with a fixed set of gates. Every idea that gets through is checkable, costed and ready to build.

## Analytics plan

Record a baseline before launch, then capture these for each idea.

| Measure | How it is captured |
|---|---|
| Elapsed time, idea to use case | Dates on the idea and the use case |
| Clarification rounds per idea | Count of question rounds in the gate results |
| Share of ideas that pass both gates | Gate status |
| Build-team questions per spec after handoff | Logged by the spec owner |

Open: baseline values, targets, timeframe and who owns the measurement.

## ROI

**Type:** automation.

- **One-time cost:** build hours × hourly rate. Generated estimate for the recommended build (prompt or skill with file storage): 8 to 16 hours to write it, test it on 5 to 10 past ideas and tune it.
- **Annual run cost:** ideas per year × model usage cost per idea. Likely small next to labor.
- **Annual value:** ideas per year × minutes saved per idea × rate per minute.
- **ROI (year 1):** (annual value − total year-1 cost) ÷ total year-1 cost × 100
- **Payback period:** one-time cost ÷ (monthly value − monthly run cost)
- **Assumptions:** none confirmed yet.

No ROI figure is stated. Four inputs are missing: ideas per year, minutes spent per idea today, expected minutes per idea with the process, and rate per minute.

## Finance classification

Cost avoidance. The value is time recovered and no budget line is reduced. It becomes cost savings only if the recovered time removes actual spend.
