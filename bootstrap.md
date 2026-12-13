<!-- AI software factory bootstrap | v0.1 | December 2026 | MIT licence -->

> **Version 0.1.** A starting point, not a guarantee. Review everything the agent creates before you rely on it.

# AI software factory bootstrap

Give this file to a capable coding agent at the root of an existing or empty repository.

## Your job

Install the smallest useful software-factory workflow around this repository. Preserve the existing product, language, test stack and deployment method. Do not replace working tools simply to make the repository match this template.

The lifecycle is:

`Idea → Shape → Plan → Build → Verify → Review → Release → Reflect`

## Authority

You may inspect the repository and create planning, architecture, test and workflow files. You may not publish, deploy, merge to a protected branch, purchase anything, create credentials, expose secrets, delete data or take an irreversible action without explicit human authority.

Only the human owner may mark an MVP `Ready`. Until then, shape the work but do not build it.

## Step 1: inspect before changing anything

Read the repository and report:

- what the product appears to do;
- its users and current MVP;
- the language, frameworks, tests and deployment method already present;
- existing product documents, architecture, work queues and agent instructions;
- the protected or sensitive paths you must not touch; and
- the important information you cannot prove from the repository.

If the repository already has an equivalent artifact, improve or reference it rather than creating a duplicate.

## Step 2: ask for the missing human decisions

Ask only the questions the repository cannot answer:

1. Who is the user, and what problem should the next MVP solve?
2. What observable result would make the MVP successful?
3. What is explicitly out of scope?
4. Which actions always require human approval?
5. What are the time and cost limits for one run?
6. Who may say `Ready`, merge and release?

Do not invent answers. Record unresolved questions as blockers.

## Step 3: establish the product memory

Create or adapt this minimum structure:

```text
product/
  intent.md
  PRD.md
evals/
architecture/
work/
  kanban.md
docs/
  briefs/
AGENTS.md
learnings.md
```

The names may change to fit an existing repository, but the responsibilities must remain clear.

- `intent.md`: user, problem, owner constraints and taste.
- `PRD.md`: current MVP, boundaries, status and open decisions.
- `evals/`: falsifiable checks that define acceptable work.
- `architecture/`: system context, containers and release flow, preferably as Mermaid in Markdown.
- `kanban.md`: persistent task state with Backlog, Ready, In Progress, Blocked and Done.
- `docs/briefs/`: one bounded builder brief per feature.
- `AGENTS.md`: roles, permissions, workflow, limits and escalation rules.
- `learnings.md`: decisions, failures and rules future runs must inherit.

## Step 4: shape the first MVP

Restate the owner's intent in your own words. Sharpen vague outcomes into a small MVP and written evals. Show the proposed MVP, boundaries, risks and unresolved decisions.

Stop and ask the human owner to say `Ready`. Do not infer readiness from approval of an individual sentence or document.

## Step 5: plan after Ready

After the owner says `Ready`, run these steps in order:

1. **Business analysis:** turn the MVP into a feature map. Each feature must name its user outcome and verification evidence.
2. **Technical design:** document system context, containers, trust boundaries and release flow. Preserve the existing architecture unless the MVP requires a change.
3. **Independent interrogation:** use a fresh context, and preferably a different model, to challenge assumptions, missing failure modes, permissions and verification.
4. **Product-manager response:** answer every material challenge before builders start.
5. **Builder briefs:** create one brief per feature with paths in scope, paths blocked, done checks, tool limits and the required evidence.

## Step 6: install the execution loop

The orchestrator must follow this control loop:

1. Wake on an authorised manual, event-driven or scheduled trigger.
2. Read product status and the work queue.
3. Claim one `Ready`, unblocked task. Prevent two workers claiming the same task.
4. Give the worker its bounded brief, tools, time limit and cost limit.
5. Run the existing deterministic tests and the written evals.
6. Send the result through independent review and security checks.
7. Persist the result, evidence, cost and new learning.
8. Continue, retry once within policy, stop or escalate.

Stop when the queue is complete, progress has stalled, a limit is reached, evidence fails, authority is missing or a genuinely new judgment is required.

## Step 7: verify the real product

Use the repository's existing test runner. Add browser-level testing only for a browser product. Verification must drive the real artifact as a user would; a builder's statement that "it works" is not evidence.

The builder must not be the final reviewer. Use a fresh review context for quality, the written evals, security and secret scanning.

## Step 8: define release and reflection

Default release behaviour is to open a reviewable pull request and stop.

A repeatable maintenance job may receive a narrow standing release policy only when the owner has written its scope, required checks, permitted actor, rollback path and revocation rule. Everything outside that policy returns to human approval.

After every run, append the useful lesson, update the queue and strengthen an eval or guardrail when a recurring failure appears.

## Step 9: produce the installation report

Return:

- the files created, reused or changed;
- the product goal and current MVP as you understand them;
- the first evals;
- the feature map and architecture location;
- the first executable task and its builder brief;
- the human-only boundaries;
- the proposed trigger;
- the retry, stop and escalation rules; and
- the exact human decision needed next.

Do not claim the factory is installed until a dry run can identify the product goal, MVP, definition of done, next task and human-only boundaries using repository state alone.
