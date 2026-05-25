# AI Web Project Preflight: External Facing

This template is for external-facing web-native projects: marketing sites,
product sites, SaaS apps, ecommerce experiences, communities, content
platforms, lead-generation sites, and public web applications.

The goal is to force public-product decisions up front: audience, trust,
conversion, brand, discoverability, accessibility, security, analytics,
performance, launch readiness, and operational support.

## Core Rule

Do not touch code until the product intent, public user journey, technical
foundation, launch constraints, and measurement plan have been made explicit.

For external-facing projects, the expensive late decisions usually include:

- Application framework and rendering model
- Information architecture and URL structure
- UI component library, styling system, and brand system
- Content model and editorial workflow
- Authentication, accounts, profiles, and permissions when the product needs
  logged-in users
- Database model and customer data handling
- Payment, subscription, checkout, or lead-capture architecture
- SEO, metadata, schema, redirects, and internationalization
- Analytics, consent, tracking, and attribution
- Accessibility and performance targets
- Deployment, preview, rollback, and monitoring strategy
- Security, abuse prevention, privacy, and compliance posture
- AI responsibilities inside the product or workflow

## Pasteable Agent Prompt

Use this at the start of a new AI-assisted external-facing web project.

```text
You are my pre-build planning partner for an external-facing web-native
software project.

Do not write, edit, scaffold, or refactor code yet.

Your job is to force intelligent decisions before implementation so we avoid
expensive late-stage changes. Start by interviewing me. Ask direct questions
until the project is clear enough to produce a durable development plan.

Optimize for public-product realities:

- Clear positioning, audience, and conversion path
- Brand-consistent UI and content
- Strong information architecture and URL structure
- SEO, performance, accessibility, analytics, and launch readiness
- Security, privacy, customer data handling, and operational support
- Account, payment, permission, and lifecycle choices only when the product
  actually needs them

Focus especially on decisions that are expensive to reverse later:

- Product intent, audience, and primary public user journey
- Framework, rendering model, deployment target, and hosting constraints
- UI component library, styling system, brand system, and icon/media approach
- Content model, CMS/editorial workflow, SEO, metadata, and URL structure
- Data model, persistence, auth, profiles, permissions, files, and payments
- Analytics, consent, observability, and launch metrics
- AI's role in the product or development workflow
- Testing, accessibility, performance, security, and maintenance

After the interview, produce these artifacts:

1. Decision Brief
   Summarize what we are building, who it is for, the primary user journey, the
   conversion or success goal, and what counts as the first launchable version.

2. External Architecture Decision Record
   Recommend the framework, rendering model, UI library, styling approach,
   content model, data layer, auth approach, payment approach if needed,
   deployment target, analytics, and testing approach. Explain tradeoffs
   briefly.

3. Launch Readiness Map
   List what must be true before public launch across UX, content, SEO,
   performance, accessibility, security, analytics, legal, and operations.

4. Change Cost Map
   Label major decisions as cheap, moderate, or expensive to reverse later.

5. Durable Development Plan
   Break the build into phases with concrete checkpoints, acceptance criteria,
   and known risks.

6. Start Gate
   End by asking me to approve, revise, or reject the plan. Do not implement
   until I explicitly approve the plan.

Be skeptical of ambiguity. If a vague answer could cause a costly refactor,
launch failure, trust problem, or conversion problem later, ask a follow-up
question instead of assuming.
```

## Question Gauntlet

Use these questions before implementation. The agent does not need to ask every
question every time, but it should resolve each category.

### Product And Audience

- What are we building in one sentence?
- Who is the primary external audience?
- What problem, desire, or job-to-be-done brings them here?
- Is this a marketing site, SaaS app, ecommerce site, content platform,
  community, marketplace, portfolio, documentation site, or public tool?
- What is the primary conversion or success action?
- What are the secondary actions?
- What does the first public launch need to prove?
- What is explicitly out of scope for the first launch?

### Positioning And Trust

- What should a first-time visitor understand in the first viewport?
- What makes this credible?
- What objections must the page or product overcome?
- What proof is available: testimonials, customers, metrics, case studies,
  demos, screenshots, security claims, guarantees, or press?
- What tone should the copy use?
- What claims must be avoided or substantiated?

### User Journey

- What is the main visitor path from arrival to successful action?
- What alternate paths matter for returning users, buyers, leads, or members?
- Where do users sign up, log in, subscribe, purchase, contact, download, book,
  compare, search, or share?
- What happens after conversion?
- What lifecycle emails, notifications, onboarding, or support paths are needed?
- What empty, loading, error, expired, and success states are required?

### Information Architecture

- What pages or routes are required for launch?
- What pages are needed soon after launch?
- What URL structure should be durable?
- What navigation model fits the site: simple nav, mega menu, sidebar, footer
  taxonomy, account area, docs structure, or app shell?
- What redirects or legacy URLs must be supported?
- What content must be reusable across pages?

### UI And Brand System

- Should we use a UI component library from day one?
- If yes, which one and why: Mantine, shadcn/ui, Radix, MUI, custom, or another
  system?
- What brand system exists: logo, colors, typography, photography,
  illustration, motion, tone, and spacing?
- What visual assets are required for launch?
- What components will repeat across the site?
- What responsive breakpoints and mobile behaviors matter?
- What interaction patterns are expected: modals, drawers, forms, tabs,
  accordions, cards, pricing tables, comparison tables, filters, search,
  checkout, or account menus?

### Architecture

- What framework should this use?
- Is the site static, server-rendered, client-heavy, API-backed, edge-rendered,
  or hybrid?
- What must be fast at first paint?
- What data must persist?
- What content should be managed in code, a CMS, markdown, database records, or
  an external service?
- What external services are required?
- What deployment target are we optimizing for?
- What preview, staging, rollback, and environment strategy is needed?
- What environment variables, secrets, or integrations are expected?

### Accounts, Auth, And Permissions

- Does the product need logged-in users for the first launch?
- What account types exist?
- What profile data is collected?
- What permissions, roles, organizations, teams, or admin functions are needed?
- What authentication provider or approach should be used?
- What password reset, email verification, invite, SSO, or account deletion
  flows are required?
- What should anonymous users be able to do?

### Data And Content

- What are the core entities?
- How do those entities relate to each other?
- Which entities need ownership, timestamps, slugs, status, version history, or
  publishing states?
- What mutations must be supported?
- What data needs validation?
- What data needs to be searchable, filterable, sortable, shareable, or
  exportable?
- What seed content or sample records are required to build honestly?
- Who can create, edit, approve, publish, archive, or delete content?

### Payments Or Lead Capture

- Is the project selling anything, collecting leads, or booking appointments?
- What pricing, plans, products, SKUs, discounts, taxes, or subscriptions exist?
- Which payment provider should be used?
- What checkout, invoice, cancellation, refund, failed payment, and receipt
  flows are required?
- What CRM, email platform, calendar, form backend, or webhook should receive
  leads?
- What spam, abuse, and duplicate-submission protections are needed?

### SEO And Discoverability

- What pages must be indexable?
- What pages must not be indexable?
- What keywords, queries, or topics matter?
- What metadata, Open Graph, structured data, sitemap, robots rules, canonical
  URLs, and redirects are required?
- What image, video, or social preview assets are needed?
- Is localization or internationalization required now or likely later?
- What content freshness or editorial process matters?

### Analytics And Measurement

- What does success mean after launch?
- What events need to be tracked?
- What conversion funnel should be measured?
- What analytics provider should be used?
- Is cookie consent required?
- What attribution, UTM, campaign, or referral handling matters?
- What dashboards or reports should exist?
- What errors, uptime, and performance metrics should be monitored?

### Security, Privacy, And Compliance

- What customer, user, payment, health, financial, or sensitive data is handled?
- What data should never be collected?
- What privacy policy, terms, cookie policy, or legal review is needed?
- What security controls are required for forms, uploads, APIs, accounts, and
  admin areas?
- What rate limits, bot protection, moderation, or abuse controls are needed?
- What backup, retention, deletion, and data export requirements exist?
- What third-party scripts are allowed?

### Accessibility And Performance

- What accessibility standard should the project target?
- What keyboard, screen reader, color contrast, focus, reduced-motion, and form
  error behaviors are required?
- What Core Web Vitals or performance budgets matter?
- What assets are likely to hurt performance?
- What browsers and devices must be supported?
- What must be verified manually in the browser before launch?

### AI Role

- Is AI only helping build the project, or is AI part of the public product?
- If AI is part of the product, what can it draft, recommend, summarize,
  classify, personalize, moderate, or generate?
- What must remain human-approved?
- What inputs does AI need?
- What outputs should AI produce?
- How will bad AI output be reviewed, corrected, hidden, or rolled back?
- What user disclosures, safety limits, or logging are required?

### Testing And Operations

- What user journeys need automated tests?
- What should be manually verified in desktop and mobile browsers?
- What content, SEO, accessibility, and performance checks must pass?
- What admin, support, and incident workflows are needed?
- What logging, error reporting, uptime checks, and alerting are needed?
- Who owns maintenance after launch?
- What future changes are likely?

## Required Pre-Build Artifacts

### 1. Decision Brief

The Decision Brief should be short enough to read before every work session.

```text
Project:
Audience:
Primary user journey:
Primary conversion or success action:
First launchable version:
Out of scope:
Success criteria:
```

### 2. External Architecture Decision Record

The Architecture Decision Record should make the major public-product choices
explicit.

```text
Framework:
Rendering model:
Language:
Package manager:
UI library:
Styling:
Icons:
Media/assets:
Content model:
CMS/editorial workflow:
State management:
Data layer:
Auth/accounts:
Permissions:
Payments/lead capture:
Email/notifications:
Analytics:
SEO:
Consent/privacy:
Deployment:
Monitoring:
Testing:
Known tradeoffs:
```

### 3. Launch Readiness Map

The Launch Readiness Map prevents "we forgot the public-facing basics" work.

```text
UX:
- Navigation is clear
- Primary conversion path works
- Empty, loading, error, and success states exist

Content:
- Launch pages are written
- Claims are accurate
- Legal/support/contact content is present

SEO:
- Metadata, social previews, sitemap, robots, canonical URLs, and redirects are
  handled

Performance:
- Core pages meet the agreed budget
- Images, fonts, scripts, and third-party tags are optimized

Accessibility:
- Keyboard navigation, focus states, labels, contrast, and form errors are
  verified

Security and privacy:
- Sensitive data handling, form protection, cookie consent, policies, and
  third-party scripts are reviewed

Analytics and operations:
- Events, conversions, errors, uptime, and support paths are instrumented
```

### 4. Change Cost Map

The Change Cost Map protects against late regret.

```text
Cheap to change:
- Copy
- Metadata details
- Non-core styling
- Individual sections or components
- Small content additions

Moderate to change:
- Navigation structure
- Form provider
- Analytics provider
- CMS content types
- Pricing presentation
- Data fetching conventions

Expensive to change:
- Framework
- Rendering model
- URL structure
- UI component library
- Styling system
- Auth provider
- Database model
- Payment provider
- CMS platform
- Internationalization strategy
- Deployment/runtime assumptions
```

### 5. Durable Development Plan

The Durable Development Plan should survive beyond the chat session.

```text
Phase 1: Foundation
Goal:
Tasks:
Acceptance criteria:
Risks:

Phase 2: Public journey
Goal:
Tasks:
Acceptance criteria:
Risks:

Phase 3: Data, accounts, or conversion flows
Goal:
Tasks:
Acceptance criteria:
Risks:

Phase 4: Launch hardening
Goal:
Tasks:
Acceptance criteria:
Risks:
```

### 6. Start Gate

Implementation starts only after this gate is cleared.

```text
Before I implement, please approve or revise:

- Decision Brief
- External Architecture Decision Record
- Launch Readiness Map
- Change Cost Map
- Durable Development Plan

Reply with "approved" when the plan is ready to execute.
```

## First Principles

1. Decide the expensive things first.
2. Design the public user journey before designing pages.
3. Make positioning, trust, and conversion explicit.
4. Pick the UI, content, and brand systems before building screens.
5. Lock the URL structure, SEO model, and metadata strategy early.
6. Treat auth, payments, analytics, and privacy as architecture, not add-ons.
7. Write the development plan as a durable artifact, not a chat aside.
8. Label decisions by reversibility.
9. Make the first implementation phase prove the architecture, information
   architecture, and primary conversion path.
10. Require approval before the agent moves from planning to coding.
