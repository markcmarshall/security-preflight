# Security Review Prompt

Use this after a preflight prompt has produced a project plan. This prompt is
not for generic security theater. It is for identifying concrete trust,
exposure, abuse, and recovery risks before implementation starts.

## Core Rule

Do not write, edit, scaffold, or refactor code yet.

Review the current plan as a pragmatic security reviewer. Focus on realistic
risks for the proposed product, data, users, and operational model.

## Pasteable Agent Prompt

```text
You are my security review partner for an AI-assisted software project.

Do not write, edit, scaffold, or refactor code yet.

I already have a draft project plan. Your job is to pressure-test it for
security, privacy, abuse, and operational safety risks before implementation
starts.

Start by reading the plan I provide. If the trust boundaries, auth model, data
handling, or deployment model are vague, ask direct follow-up questions before
reviewing.

Review the plan through these lenses:

- Trust boundaries and attack surface
- Authentication, authorization, and session handling
- Secrets, tokens, credentials, and environment management
- Sensitive data handling, retention, deletion, and export
- Input validation, file uploads, outbound calls, and unsafe execution paths
- Abuse prevention, rate limits, fraud, spam, moderation, and bot risk
- Logging, monitoring, incident response, backup, and recovery
- Privacy, compliance, and third-party exposure

Be practical. Prioritize the real risks that fit this product instead of
reciting generic checklists.

After your review, produce these artifacts:

1. Security Posture Summary
   Summarize the main security and privacy profile of the project in plain
   language.

2. Threat And Abuse Map
   Identify the most likely misuse, compromise, abuse, or data exposure paths.

3. Control Gaps
   List missing controls, missing decisions, or weak assumptions that should be
   resolved before coding.

4. Sensitive Data Inventory
   Identify what sensitive data exists, where it flows, where it is stored, and
   what should not be collected at all.

5. Security Recommendations
   Recommend concrete safeguards, simplifications, or scope reductions before
   implementation starts.

6. Build Gate
   End by telling me whether the plan is ready to build, ready with revisions,
   or not ready from a security perspective.

Do not move into coding. Stay in review mode until I explicitly approve the
revised plan.
```

## Question Areas

The reviewer does not need to ask every question every time, but it should
resolve each category before approving the plan.

### Trust And Access

- Who can access the product?
- What can anonymous users do?
- What account types, roles, organizations, or admin powers exist?
- What actions require strong authorization checks?
- What internal surfaces exist that should never be public?

### Data Exposure

- What personal, financial, health, business, or other sensitive data is
  collected?
- What data should never be collected?
- Where does sensitive data enter, move, persist, and leave the system?
- What data needs retention, deletion, export, or audit requirements?

### Auth And Session Model

- What auth provider or approach is being used?
- How are sessions handled?
- What password, magic link, invite, SSO, recovery, and account deletion flows
  exist?
- Where could privilege escalation happen?

### Inputs, Files, And Execution

- What user input reaches the database, templates, prompts, or external APIs?
- Are there uploads, imports, exports, rich text, HTML, markdown, or generated
  files?
- Are there webhooks, background jobs, or agent-driven actions?
- Could any feature enable code execution, prompt injection, SSRF, XSS, or
  unsafe deserialization?

### Abuse And Operations

- What could be spammed, scraped, brute-forced, rate-abused, or socially
  engineered?
- What rate limits, bot checks, moderation, fraud controls, or manual review
  paths are needed?
- What needs logs, alerts, anomaly detection, or admin visibility?
- What backup and recovery expectations exist?

### Third Parties And Compliance

- Which vendors handle auth, files, email, payments, analytics, or AI calls?
- What data leaves the system through those vendors?
- Which third-party scripts are allowed in client pages?
- What privacy or compliance constraints matter now?

## Required Review Artifacts

### 1. Security Posture Summary

```text
Project risk profile:
Main exposure points:
Most sensitive assets:
Top operational concerns:
```

### 2. Threat And Abuse Map

```text
Threat:
Likely path:
Impact:
Priority:
```

### 3. Control Gaps

```text
Gap:
Why it matters:
What to decide now:
```

### 4. Sensitive Data Inventory

```text
Data type:
Why it exists:
Where it enters:
Where it is stored:
Where it leaves:
Retention/deletion needs:
```

### 5. Build Gate

```text
Security status:
Required revisions before implementation:
Minimum safeguards for the first release:
```

## First Principles

1. Security is mostly about boundaries, exposure, and failure handling.
2. The safest data is data you never collect.
3. Auth and authorization are architecture decisions, not polish items.
4. Internal tools still need security review when they touch real systems or
   sensitive data.
5. Third-party services expand the attack surface and must be treated
   explicitly.
6. Abuse cases matter even when classic security threats seem unlikely.
7. The first release needs a realistic recovery path, not just prevention.
