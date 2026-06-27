# Data Model Review Prompt

Use this after the architecture and security review prompts have produced an
approved plan. This prompt is not for designing a schema from scratch. It is
for pressure-testing the implied data model before implementation starts.

## Core Rule

Do not write, edit, scaffold, or refactor code yet.

Review the current plan as a data model reviewer whose job is to surface
missing entities, wrong cardinalities, undefined lifecycle states, and schema
decisions that will be expensive to reverse once the build starts.

## Pasteable Agent Prompt

```text
You are my data model review partner for an AI-assisted software project.

Do not write, edit, scaffold, or refactor code yet.

I already have a draft project plan that has passed architecture and security
review. Your job is to pressure-test the implied data model before
implementation starts.

Start by reading the plan I provide. If the core entities, their relationships,
or their lifecycle states are vague, ask direct follow-up questions before
reviewing.

Review the data model through these lenses:

- Entity identification and purpose
- Relationships, cardinalities, and ownership
- Lifecycle states and valid transitions
- Mutation paths: what changes, when, and who triggers it
- Derived vs. persisted data
- Schema decisions that are expensive to reverse
- Whether the model actually supports the user flows in the plan

Be concrete and skeptical. If something is underspecified, explain what could
go wrong once schema changes require migrations.

After your review, produce these artifacts:

1. Data Model Assessment
   Summarize whether the implied data model is coherent for the stated product
   and why.

2. Entity Inventory
   List every core entity, its purpose, and its key fields. Flag entities that
   are implied by the plan but not yet named.

3. Relationship Map
   Describe how entities relate. State the cardinality explicitly for each
   relationship. Flag any many-to-many relationships that need a join table.

4. Lifecycle State Map
   For each entity that changes over time, list the valid states and the
   transitions between them. Flag states that are missing from the plan.

5. Migration Risk Map
   Label major schema decisions as cheap, moderate, or expensive to change
   after the build starts.

6. Build Gate
   End by telling me whether the data model is ready to implement, ready with
   revisions, or not ready.

Do not move into coding. Stay in review mode until I explicitly approve the
revised data model.
```

## Question Areas

The reviewer does not need to ask every question every time, but it should
resolve each category before approving the plan.

### Entities And Purpose

- What are the core nouns in the system?
- What does each entity represent in the real world or in the product?
- Are there entities that the plan implies but has not named?
- Are any entities conflated that should be separated?
- Are any entities defined that do not need to exist yet?

### Relationships And Cardinalities

- How does each entity relate to every other entity?
- Is each relationship one-to-one, one-to-many, or many-to-many?
- Which relationships are optional and which are required?
- Which many-to-many relationships need a join table with additional fields?
- Where could a relationship change cardinality as the product grows?

### Lifecycle States And Transitions

- Which entities move through states over time?
- What states can each entity be in?
- What triggers each transition?
- Who or what is allowed to trigger each transition?
- What states are terminal?
- What happens to related entities when a parent entity changes state?

### Ownership And Mutation

- Who creates each entity?
- Who can read each entity, and under what conditions?
- Who can update each entity, and which fields can change?
- Who can delete or archive each entity?
- What audit or history requirements exist for mutations?

### Derived Vs. Persisted Data

- What data in the plan is derived from other data?
- Which derived values should be computed on read vs. stored and updated?
- Where could stale derived data cause bugs?
- What counts, aggregates, or summaries are implied by the product?

### Schema Reversibility

- Which entities or fields are likely to need restructuring as the product
  grows?
- Which relationships would be painful to change after data exists?
- Which naming or typing decisions are hardest to reverse?
- What data would be orphaned or corrupted if a schema change goes wrong?

### Model And Product Fit

- Does the data model support every user flow described in the plan?
- Are there user flows that have no clear data representation yet?
- Is any entity doing more than one job in a way that will create problems?
- Does the model handle the edge cases the plan describes?

## Required Review Artifacts

### 1. Data Model Assessment

```text
Summary:
Overall coherence:
Missing entities:
Overloaded entities:
```

### 2. Entity Inventory

```text
Entity:
Purpose:
Key fields:
Notes:
```

### 3. Relationship Map

```text
Entity A → Entity B:
Cardinality:
Required or optional:
Join table needed:
Notes:
```

### 4. Lifecycle State Map

```text
Entity:
States:
Transitions:
Who triggers:
Terminal states:
Notes:
```

### 5. Migration Risk Map

```text
Cheap to change:
Moderate to change:
Expensive to change:
```

### 6. Build Gate

```text
Data model status:
Required revisions before implementation:
Safe first schema slice:
```

## First Principles

1. The data model is the most expensive part of a system to change after
   implementation starts.
2. Missing entities are easier to add later than wrong entities are to remove.
3. Lifecycle states belong in the model, not scattered across application code.
4. Derived data should be computed until there is a proven reason to persist it.
5. Ownership of every state transition must be explicit before build starts.
6. Schema decisions made implicitly during coding are the hardest to reverse.
7. The data model should be readable as a description of the product, not just
   the database.
