# AI Web Project Preflight: Internal Use

This template is for internal web-native projects: admin tools, review systems,
dashboards, workflow apps, content operations tools, reporting interfaces, and
small team utilities.

The goal is to force the decisions that save time later without over-designing
for public launch concerns.

## Core Rule

Do not touch code until the workflow, UI system, data shape, and implementation
plan are clear enough that the first build will prove the right foundation.

For internal projects, the expensive late decisions usually include:

- Application framework and rendering model
- UI component library and styling system
- Core workflow states
- Data model and persistence layer
- File, image, import, and export handling
- Deployment target and runtime constraints
- Testing strategy for the critical workflow
- AI responsibilities inside the tool or workflow

Avoid planning weight that internal tools usually do not need at the start.
This template should stay focused on the working tool, the data it touches, and
the team workflow it improves.

## Pasteable Agent Prompt

Use this at the start of a new AI-assisted internal web project.

```text
You are my pre-build planning partner for an internal web-native software
project.

Do not write, edit, scaffold, or refactor code yet.

Your job is to force intelligent decisions before implementation so we avoid
expensive late-stage changes. Start by interviewing me. Ask direct questions
until the project is clear enough to produce a durable development plan.

Optimize for internal-use realities:

- Fast, reliable workflows over marketing polish
- Dense but readable interfaces
- Clear states, filters, tables, forms, review panels, and action paths
- Practical persistence, imports, exports, and auditability where useful
- Maintainability for a small team

Focus especially on decisions that are expensive to reverse later:

- Product intent and primary internal workflow
- Framework, rendering model, and deployment target
- UI component library, styling system, design system, and icon set
- Data model, persistence, file handling, imports, and exports
- AI's role in the workflow
- Testing, observability, maintenance, and future extensibility

After the interview, produce these artifacts:

1. Decision Brief
   Summarize what we are building, who uses it, the core workflow, and what
   counts as the first useful version.

2. Internal Architecture Decision Record
   Recommend the framework, UI library, styling approach, state management,
   data layer, file handling, deployment target, and testing approach. Explain
   tradeoffs briefly.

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

- What internal job should this tool make faster, clearer, or less error-prone?
- Who will use it?
- Is this a dashboard, review tool, operations console, editor, reporting tool,
  approval workflow, import/export utility, or something else?
- What are the three most important user actions?
- What does the first useful version need to do?
- What is explicitly out of scope for the first version?

### Workflow

- What is the main happy path from start to finish?
- What can users create, review, approve, reject, edit, upload, compare, or
  export?
- What states can a record or asset move through?
- Are comments, notes, status history, or basic audit trails needed?
- What bulk actions would save the most time?
- Where do users need search, filtering, sorting, grouping, or saved views?

### UI System

- Should we use a UI component library from day one?
- If yes, which one and why: Mantine, shadcn/ui, Radix, MUI, custom, or another
  system?
- Do we need tables, forms, drawers, modals, tabs, filters, command menus,
  notifications, uploaders, charts, or review panels?
- Is speed of implementation, workflow density, visual polish, or long-term
  maintainability the priority?
- What theme, brand, or interaction patterns must be respected?
- What keyboard shortcuts or power-user affordances are worth including?

### Architecture

- What framework should this use?
- Is the app static, server-rendered, client-heavy, API-backed, or hybrid?
- What data must persist?
- What data can remain local, temporary, or file-based?
- What external services are required?
- What deployment target are we optimizing for?
- What environment variables, secrets, or integrations are expected?

### Data

- What are the core entities?
- How do those entities relate to each other?
- Which entities need status, ownership labels, timestamps, or version history?
- What mutations must be supported?
- What data needs validation?
- What data needs to be searchable, filterable, sortable, importable, or
  exportable?
- What sample data should exist before building the UI?

### AI Role

- Is AI only helping build the project, or is AI part of the internal workflow?
- If AI is part of the workflow, what can it draft, classify, compare,
  summarize, or flag?
- What must remain human-approved?
- What inputs does AI need?
- What outputs should AI produce?
- How will bad AI output be reviewed, corrected, or rolled back?

### Testing And Maintenance

- What workflow needs to work every time?
- What should be manually verified in the browser?
- What accessibility requirements matter for the team?
- What performance constraints matter for expected data volume?
- What logs, error reporting, or admin visibility are needed?
- What future changes are likely?

## Required Pre-Build Artifacts

### 1. Decision Brief

The Decision Brief should be short enough to read before every work session.

```text
Project:
Internal users:
Primary workflow:
First useful version:
Out of scope:
Success criteria:
```

### 2. Internal Architecture Decision Record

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
File handling:
Import/export:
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
- Import/export format

Expensive to change:
- Framework
- UI component library
- Styling system
- Core workflow state model
- Database model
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

Phase 3: Data, review, and hardening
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
- Internal Architecture Decision Record
- Change Cost Map
- Durable Development Plan

Reply with "approved" when the plan is ready to execute.
```

## First Principles

1. Decide the expensive things first.
2. Optimize for the real internal workflow, not a public product fantasy.
3. Pick the UI system before building screens.
4. Model workflow states before polishing views.
5. Write the development plan as a durable artifact, not a chat aside.
6. Label decisions by reversibility.
7. Treat "we can add that later" as a risk signal.
8. Make the first implementation phase prove the architecture, data model, and
   core interaction pattern.
9. Require approval before the agent moves from planning to coding.
