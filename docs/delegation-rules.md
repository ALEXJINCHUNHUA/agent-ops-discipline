# Delegation Rules

Rules for handing work to sub-agents, specialist models, scheduled jobs, and external tools — learned from watching each of them guess wrong in a different direction.

## 1. Every work order carries a Never line

Every delegation brief has four fixed lines:

- **Name** — who this worker is
- **Role** — what it is responsible for in general
- **This task** — the concrete job, with delivery spec pinned down (file format, exact filename, target folder, read-back verification fields)
- **Never** — what it must never do, including content red lines

Red lines are not assembled from scattered rules and the worker's memory. They are written into *every* order, so the worker never has to guess its boundaries.

## 2. Autonomy is earned by count, not by feel

A routine action (scheduled job, recurring worker task) must run clean under review **at least 3 times** before it graduates from per-run approval/verification to no-approval.

Three action classes never graduate, regardless of track record:

- Sending anything externally
- Refunds / payments
- Deletion

Graduation is by counted clean runs, never by confidence.

## 3. Missing source: say so. Nothing new: leave a trace.

- When a data source fails, the report must say so explicitly. Substituting stale data or estimated values is forbidden.
- A routine job with nothing new to report still leaves one line: "nothing new." Silence must never be ambiguous between "ran, all quiet" and "the job is dead."

## 4. Workers draft; they do not send

External-facing output from any worker is a draft. It passes a lead-agent check against the canonical record, and the principal approves before anything is sent. Commitments (promises, prices, deadlines) are always the principal's call.

## 5. Acceptance = opened and verified

A delivery counts as received only when the lead agent has opened it and verified the full content — not when the worker claims it was sent, saved, or uploaded. Verification fields are named in the work order itself (see rule 1).

## 6. One canonical record

When a worker's output conflicts with the canonical files, the files win and the conflict is reported. Workers never maintain a competing version of the truth.
