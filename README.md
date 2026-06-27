# Security Preflight

Launch with a plan, not a breach.

Prompt resources for frontloading security, architecture, data model, and
product decisions before AI-assisted implementation starts.

> Open resource from [Inference Security](https://inferencesecurity.ai) — AI security for teams building with AI.

Frontload the decisions that are expensive to reverse later. Do not ask the
agent to write code first. Ask it to clarify the product, trust boundaries,
architecture, and risks first.

## Start Here

Use this as the default path:

1. Copy this prompt into a new agent session.
2. Answer the questions it asks.
3. Do not let the agent write code yet.

```text
You are my pre-build planning guide for a software project.

Do not write, edit, scaffold, or refactor code yet.
Do not run commands.
Do not install dependencies.
Do not create or modify files.

Your job is to choose the right planning path before implementation. Start by
interviewing me to determine:

- whether this is an internal tool or an external-facing product
- who the users are
- what the first useful version needs to do
- which architecture and security decisions are likely to be expensive later

Then do the following:

1. Tell me whether I should use the internal or external preflight path.
2. Explain that choice briefly.
3. Ask the questions needed to create a solid pre-build plan.
4. Produce the plan in a durable format.
5. Tell me to run an architecture review on that plan.
6. Tell me to run a security review on that plan.
7. Tell me to run a data model review on that plan.
8. Do not start implementation until I explicitly approve the reviewed plan.

Be skeptical of ambiguity. If a vague answer could cause expensive rework,
security issues, or a weak foundation later, ask follow-up questions instead of
assuming.
```

If the agent starts coding, you are no longer in the planning flow this repo is
designed for.

## What This Prompt Does

This prompt tells the agent to:

1. Stay out of implementation mode.
   It tells the agent not to write, edit, scaffold, or refactor code yet.

2. Figure out what kind of project you are building.
   It asks questions to determine whether the project is an internal tool or an
   external-facing product.

3. Interview you before making technical recommendations.
   It asks about users, the first useful version, and the decisions most likely
   to be expensive later.

4. Produce a durable pre-build plan.
   It turns the conversation into a plan you can review and reuse.

5. Route you into architecture, security, and data model review.
   It stops after planning and directs you into the next three review steps.

6. Wait for explicit approval before coding.
   It does not start building until the reviewed plan is approved.

## What This Prompt Does Not Do

This prompt is intentionally narrow:

- It does not ask the agent to run commands
- It does not ask the agent to install dependencies
- It does not ask the agent to create or modify files
- It does not ask the agent to make product or security decisions silently
- It does ask the agent to interview you, explain its routing choice, and stop
  before coding

The goal is not automation for its own sake. The goal is to force clarity
before implementation starts.

## What To Do Next

After the prompt produces a plan:

1. Run the architecture review on that plan.
2. Run the security review on that plan.
3. Run the data model review on that plan.
4. Revise the plan until all three reviews say it is ready.
5. Only then ask the agent to implement.

If you do not want to use the meta-prompt, use the decision tree below.

## Which Prompt Do I Use?

Use this decision tree.

### 1. What are you building?

If you are building something mainly used by your team or inside a company, use
[prompts/preflight/internal-web-preflight.md](prompts/preflight/internal-web-preflight.md).

Examples:

- Admin tool
- Dashboard
- Review system
- Workflow app
- Content operations tool
- Reporting interface

If you are building something used by customers, visitors, or the public, use
[prompts/preflight/external-web-preflight.md](prompts/preflight/external-web-preflight.md).

Examples:

- Marketing site
- SaaS app
- Ecommerce site
- Public web app
- Community
- Lead-generation site

### 2. Do you already have a project plan?

If no:

- Start with one of the preflight prompts above.

If yes:

- Run [prompts/reviews/architecture-review.md](prompts/reviews/architecture-review.md)
- Then run [prompts/reviews/security-review.md](prompts/reviews/security-review.md)
- Then run [prompts/reviews/data-model-review.md](prompts/reviews/data-model-review.md)

### 3. When should you ask the agent to code?

Only after:

- The preflight prompt has produced a clear plan
- The architecture review has identified and resolved major issues
- The security review has identified and resolved major issues
- The data model review has identified and resolved major issues
- You explicitly approve the revised plan

This is the `go / no-go` point for implementation.

## Why Architecture, Security, And Data Model Are Separate

They are related, but they are not the same thing.

- Architecture decides system shape, boundaries, data flow, and change cost.
- Security stress-tests those decisions against misuse, compromise, abuse, and
  operational failure.
- Data model review surfaces missing entities, wrong cardinalities, undefined
  lifecycle states, and schema decisions that are expensive to reverse.

Splitting them keeps each prompt focused enough to be usable.

## Repo Structure

```text
prompts/
  preflight/
    internal-web-preflight.md
    external-web-preflight.md
  reviews/
    architecture-review.md
    security-review.md
    data-model-review.md
```

## Repo Thesis

This repo is for frontloading the decisions that are expensive to reverse in
AI-assisted web product development before implementation starts.

More specifically:

- It is for teams and individuals who want a more disciplined pre-build review
  process
- It is focused on web-native products and tools
- It is designed to force clarity before code exists
- It is meant to reduce expensive rework in security, architecture, and product
  structure

This repo is not trying to cover every kind of software project.

It is not:

- a general software architecture encyclopedia
- a generic application security checklist repo
- a giant library of prompts for every platform and stack
- a replacement for engineering judgment
- a collection of implementation prompts

The core value proposition is narrow on purpose:

- help people ask better questions before building
- make security-critical decisions explicit early
- route projects through review before code

## Scope Boundaries

The center of gravity is:

- internal web products
- external-facing web products
- architecture review before implementation
- security review before implementation
- data model review before implementation

A new prompt should be added only if it strengthens that core.

## Prompt Inclusion Criteria

Before adding a new prompt, ask:

1. Does this represent a meaningfully different pre-build decision problem?
2. Will the intended user reliably know when to use it?
3. Does it prevent a class of expensive mistakes the current prompts miss?
4. Does this repo have a clear point of view here, not just a checklist?
5. Will it deepen the repo's thesis instead of diluting it?

If the answer to any of these is no, the prompt probably does not belong here.

## Design Rules For New Prompts

Every prompt in this repo should:

- Tell the agent not to write code yet
- Start by interviewing the user when critical information is missing
- Focus on expensive-to-reverse decisions
- Produce durable artifacts, not a one-off chat answer
- End with a clear approval gate before implementation
