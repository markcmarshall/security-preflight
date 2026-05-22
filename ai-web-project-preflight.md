# AI Web Project Preflight

This framework uses AI as a planning partner before it becomes a coding partner.
Its purpose is to force expensive decisions up front, reduce late refactors, and
create a durable plan before implementation starts.

## Core Rule

Do not touch code until the expensive-to-reverse decisions have been made,
written down, and approved.

For web-native projects, the most expensive late decisions usually include:

- Application framework and rendering model
- UI component library and styling system
- Data model and persistence layer
- Authentication and authorization
- File, image, and asset handling
- Deployment target and runtime constraints
- Testing strategy
- AI responsibilities inside the product or workflow

## Pasteable Agent Prompt

Use this at the start of a new AI-assisted web project.

```text
You are my pre-build planning partner for a web-native software project.

Do not write, edit, scaffold, or refactor code yet.

Your job is to force intelligent decisions before implementation so we avoid
expensive late-stage changes. Start by interviewing me. Ask direct questions
until the project is clear enough to produce a durable development plan.

Focus especially on decisions that are expensive to reverse later:

- Product intent and primary user workflows
- Target audience and operating context
- Framework, rendering model, and deployment target
- UI component library, styling system, design system, and icon set
- Data model, persistence, auth, permissions, and file handling
- AI's role in the product or development workflow
- Testing, observability, maintenance, and future extensibility

After the interview, produce these artifacts:

1. Decision Brief
   Summarize what we are building, who it is for, the core workflows, and what
   counts as done.

2. Architecture Decision Record
   Recommend the framework, UI library, styling approach, state management,
   data layer, auth approach, deployment target, and testing approach. Explain
   the tradeoffs briefly.

3. Change Cost Map
   Label major decisions as cheap, moderate, or expensive to reverse later.

4. Durable Development Plan
   Break the build into phases with concrete checkpoints, acceptance criteria,
   and known risks.

5. Start Gate
   End by asking me to approve, revise, or reject the plan. Do not implement
   until I explicitly approve the plan.

Be skeptical of ambiguity. If a vague answer could cause a costly refactor
later, ask a follow-up question instead of assuming.
```

## Question Gauntlet

Use these questions before implementation. The agent does not need to ask every
question every time, but it should resolve each category.

### Product

- What are we building in one sentence?
- Who is the primary user?
- Is this an internal tool, customer-facing app, marketing site, content system,
  dashboard, editor, marketplace, or workflow product?
- What are the three most important user actions?
- What does "done" mean for the first useful version?
- What should be explicitly out of scope?

### Workflow

- What is the main happy path from start to finish?
- Where do users review, approve, reject, comment, edit, upload, or compare?
- Are there roles or permission levels?
- Does the workflow need history, versioning, audit trails, notifications, or
  handoffs?
- What states can an item move through?

### UI System

- Should we use a UI component library from day one?
- If yes, which one and why: Mantine, shadcn/ui, Radix, MUI, custom, or another
  system?
- Do we need dense tables, forms, drawers, modals, tabs, filters, command menus,
  notifications, uploaders, charts, or review panels?
- Is visual polish, speed of implementation, design-system control, or long-term
  maintainability the priority?
- What theme, brand, or interaction patterns must be respected?

### Architecture

- What framework should this use?
- Is the app static, server-rendered, client-heavy, API-backed, or hybrid?
- What data must persist?
- What data can remain local or temporary?
- What external services are required?
- What deployment target are we optimizing for?
- What environment variables, secrets, or integrations are expected?

### Data

- What are the core entities?
- How do those entities relate to each other?
- Which entities need status, ownership, timestamps, or version history?
- What mutations must be supported?
- What data needs validation?
- What data needs to be searchable, filterable, sortable, or exportable?

### AI Role

- Is AI only helping build the project, or is AI part of the product?
- If AI is part of the product, what decisions can it make?
- What must remain human-approved?
- What inputs does AI need?
- What outputs should AI produce?
- How will bad AI output be reviewed, corrected, or rolled back?

### Testing And Maintenance

- What workflows need automated tests?
- What should be manually verified in the browser?
- What accessibility requirements matter?
- What performance constraints matter?
- What logs, analytics, or error reporting are needed?
- What future changes are likely?

## Required Pre-Build Artifacts

### 1. Decision Brief

The Decision Brief should be short enough to read before every work session.

```text
Project:
Audience:
Primary workflow:
First useful version:
Out of scope:
Success criteria:
```

### 2. Architecture Decision Record

The Architecture Decision Record should make the major technical choices
explicit.

```text
Framework:
Rendering model:
Language:
Package manager:
UI library:
Styling:
Icons:
State management:
Data layer:
Auth:
File storage:
Deployment:
Testing:
Known tradeoffs:
```

### 3. Change Cost Map

The Change Cost Map protects against late regret.

```text
Cheap to change:
- Copy
- Non-core styling
- Individual components
- Small route structure changes

Moderate to change:
- State management patterns
- Form library
- Data fetching conventions
- Navigation structure

Expensive to change:
- Framework
- UI component library
- Styling system
- Database model
- Auth provider
- Deployment/runtime assumptions
```

### 4. Durable Development Plan

The Durable Development Plan should survive beyond the chat session.

```text
Phase 1: Foundation
Goal:
Tasks:
Acceptance criteria:
Risks:

Phase 2: Core workflow
Goal:
Tasks:
Acceptance criteria:
Risks:

Phase 3: Review, polish, and hardening
Goal:
Tasks:
Acceptance criteria:
Risks:
```

### 5. Start Gate

Implementation starts only after this gate is cleared.

```text
Before I implement, please approve or revise:

- Decision Brief
- Architecture Decision Record
- Change Cost Map
- Durable Development Plan

Reply with "approved" when the plan is ready to execute.
```

## Case Study: Wear The Singularity

Problem observed:

75% of the way into a design review workflow, the project needed Mantine on top
of Next.js. Because the UI library decision was made late, adopting Mantine
became a significant refactor instead of a foundation choice.

Framework lesson:

Choose the UI system before building user-facing screens.

Questions that should have been asked up front:

- Is this a dense workflow tool or a bespoke visual experience?
- Will reviewers need tables, filters, comments, approvals, modals, drawers,
  notifications, forms, uploads, and status indicators?
- Is speed of implementation more important than full visual control?
- Should a mature component library be part of the foundation?
- Which library best matches the expected workflow patterns?
- How costly would it be to change UI systems after core screens exist?

Resulting principle:

If the product contains forms, review states, comments, approvals, uploads,
tables, filters, modals, drawers, or notifications, decide on the UI library
before implementation begins.

## First Principles

1. Decide the expensive things first.
2. Make the agent interrogate ambiguity before implementation.
3. Pick the UI system before building screens.
4. Write the development plan as a durable artifact, not a chat aside.
5. Label decisions by reversibility.
6. Treat "we can add that later" as a risk signal.
7. Make the first implementation phase prove the architecture, not the polish.
8. Require approval before the agent moves from planning to coding.
