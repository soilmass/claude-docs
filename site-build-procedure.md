# Website Build Procedure

**Company Standard Operating Procedure**
*Hybrid Waterfall-Agile Methodology*

Discovery → Requirements → Design → Build → Hardening → Launch → Optimize

| | |
|---|---|
| **Version** | 1.0 |
| **Document Owner** | [Insert Owner] |
| **Last Reviewed** | [Insert Date] |

---

## Table of Contents

1. [Purpose & Scope](#1-purpose--scope)
2. [Methodology Overview](#2-methodology-overview)
3. [Roles & Responsibilities](#3-roles--responsibilities)
4. [Phase 1 — Discovery & Strategy](#4-phase-1--discovery--strategy)
5. [Phase 2 — Requirements & Architecture](#5-phase-2--requirements--architecture)
6. [Phase 3 — Design](#6-phase-3--design)
7. [Phase 4 — Build (Iterative Execution)](#7-phase-4--build-iterative-execution)
8. [Phase 5 — Pre-Launch Hardening](#8-phase-5--pre-launch-hardening)
9. [Phase 6 — Launch](#9-phase-6--launch)
10. [Phase 7 — Post-Launch (Stabilize → Measure → Optimize)](#10-phase-7--post-launch-stabilize--measure--optimize)
11. [Change Control](#11-change-control)
12. [Standard Deliverables Index](#12-standard-deliverables-index)
13. [Phase Gate Matrix](#13-phase-gate-matrix)
14. [Tools & Tech Stack Reference](#14-tools--tech-stack-reference)
15. [Anti-Patterns to Avoid](#15-anti-patterns-to-avoid)
16. [Glossary](#16-glossary)

---

## 1. Purpose & Scope

This procedure defines how our company plans, designs, builds, launches, and continuously improves websites. It is the source of truth for project structure, deliverables, gates, roles, and quality standards. Every website project — whether a marketing site, e-commerce platform, web application, or microsite — follows this procedure unless an exception is formally approved by the project sponsor.

The methodology is intentionally hybrid: waterfall-style planning and gates frame the project (locked scope, fixed milestones, comprehensive documentation), and agile-style sprints govern execution (iterative delivery, continuous testing, regular stakeholder feedback). This combination captures the predictability stakeholders need with the adaptability execution requires.

### 1.1 When to Use This Procedure

Use this procedure for any website initiative that meets one or more of the following:

- New site builds or full redesigns of an existing site
- Significant restructures (information architecture changes, platform migrations, major template overhauls)
- E-commerce or transactional site projects of any size
- Sites with regulatory, accessibility, or contractual obligations requiring documented audit trails

For minor updates (content edits, single-page additions, small visual changes), use the lightweight Change Request workflow described in Section 11 rather than launching a full project.

### 1.2 Guiding Principles

- **Measure twice, cut once.** The cost to fix a problem at the requirements stage is a tiny fraction of the cost to fix it after launch. Invest accordingly.
- **Fixed at the gate, flexible within the sprint.** Once a phase passes its gate, its outputs become the contract. Inside execution, we iterate freely. Across gates, we use formal change control.
- **Continuous testing, not end-loaded QA.** Quality is built in, not inspected in. Tests run on every pull request. Accessibility and performance are checked throughout, not retrofitted at the end.
- **Two search surfaces.** Every site is now optimized for both classic search (Google organic) and AI answer engines (ChatGPT, Perplexity, Gemini, Google AI Overviews). Plan, build, and measure for both.
- **Launch is not the finish line.** The site is a product, not a project. Stabilize, measure, and optimize sprints follow every launch.
- **Documentation is a living artifact.** Specs, IA, and design systems get updated as decisions evolve. Stale docs are worse than no docs.

---

## 2. Methodology Overview

Every project moves through seven phases. The first three are waterfall-style: each one ends with a formal gate that must be approved before the next begins. The build phase is agile-style with sprints. Hardening, launch, and post-launch are sequential but tight-cycled.

### 2.1 Phase Map

| Phase | Duration | Style | Output |
|---|---|---|---|
| 1. Discovery & Strategy | 1–6 weeks | Waterfall | Vision, goals, personas, competitive landscape |
| 2. Requirements & Architecture | 2–4 weeks | Waterfall | SRS, IA, tech architecture, content/SEO plan |
| 3. Design | 3–6 weeks | Waterfall (with iteration) | Wireframes, prototypes, design system |
| 4. Build | Varies (4–16 weeks) | Agile sprints | Working software, sprint by sprint |
| 5. Pre-Launch Hardening | 1–2 weeks | Sequential | Production-ready build, signed off |
| 6. Launch | Days | Sequential | Live site, monitoring active |
| 7. Post-Launch | Ongoing | Iterative | Stabilization, measurement, optimization |

### 2.2 Phase Gates

Every phase ends with a formal gate review. The gate is not a status update — it is a go/no-go decision attended by the project sponsor, project manager, and named approvers for each deliverable. The gate package (deliverables, signed acceptance criteria, open risks) is circulated 48 hours in advance. A phase does not begin until the prior gate is approved in writing.

> **The hybrid contract**
>
> Until a gate is approved, deliverables are flexible and changes are absorbed in the working phase. Once approved, that phase's outputs are locked. Subsequent change requests are managed through formal change control (Section 11) — with explicit cost, schedule, and trade-off impact assessed before approval.

---

## 3. Roles & Responsibilities

On any given project, one person may hold multiple roles, but every role must be filled. If a role is unfilled, the project sponsor must explicitly accept the risk in writing.

| Role | Owns | Key Deliverables |
|---|---|---|
| **Project Sponsor** | Funding, scope authority, executive approval at every gate | Gate approvals, change request decisions, escalation resolution |
| **Project Manager (PM)** | Schedule, budget, risk register, communications, ceremony cadence | Project plan, status reports, retro outcomes, change log |
| **Business Analyst (BA)** | Requirements elicitation, SRS authorship, traceability | SRS, user stories, acceptance criteria, change impact analyses |
| **UX / UI Designer** | User research, IA, wireframes, prototypes, design system | Personas, sitemap, user flows, hi-fi designs, design tokens |
| **Tech Lead / Architect** | Technical architecture, stack selection, code quality, technical risk | Architecture document, ADRs, code review standards, perf budget |
| **Frontend & Backend Developers** | Implementation, unit tests, code reviews, technical documentation | Production code, tests, deployment scripts, technical docs |
| **QA Lead** | Test strategy, test plan, automation, regression, defect triage | Test plan, test cases, defect reports, release readiness sign-off |
| **Content Lead** | Editorial strategy, content production, voice/tone, content QA | Content matrix, page briefs, copy, content calendar |
| **SEO Lead** | Keyword research, on-page strategy, AI search visibility, technical SEO | SEO/GEO plan, schema spec, redirect map, ranking baseline |
| **DevOps / Release Manager** | CI/CD, environments, deploys, monitoring, rollback | Pipeline, environment configs, runbook, observability stack |
| **Accessibility Specialist** | WCAG conformance, manual a11y audits, remediation guidance | A11y audit reports, conformance statement |
| **Stakeholder Group** | Domain input, UAT execution, business signoff | UAT results, gate sign-offs |

---

## 4. Phase 1 — Discovery & Strategy

Discovery is where the project earns its right to exist. The deliverables produced here become the strategic reference for every downstream decision. Skipping or rushing discovery is the single most reliable predictor of project failure.

### 4.1 Activities

1. **Kickoff workshop** with project sponsor and core stakeholders. Establish project vision, business outcomes, success criteria, and constraints (budget, timeline, regulatory).
2. **Stakeholder interviews.** Conduct one-on-one or small-group interviews with decision-makers, internal subject-matter experts, and customer-facing teams.
3. **User research.** Mix of user interviews, surveys, and analytics review of any existing site. Build evidence-based personas — never invented ones.
4. **Competitive and market analysis.** Identify three to five direct competitors and two to three aspirational benchmarks. Document feature gaps, positioning differences, and SERP/AI-citation patterns.
5. **Vision and value proposition drafting.** One- to two-page document framing the problem, target market, differentiation, and expected business impact.
6. **KPI and measurement definition.** Translate business outcomes into measurable KPIs. Define what success looks like before defining what we're building.
7. **Initial risk identification.** Capture top risks (technical, commercial, organizational, regulatory) and proposed mitigations into the risk register.

### 4.2 Deliverables

- Project Vision & Value Proposition (1–2 pages)
- Stakeholder Map and decision-maker matrix
- Personas (3–5 evidence-based, with jobs-to-be-done)
- Competitive Analysis report
- KPI & Success Metrics document
- Initial Risk Register
- Discovery Findings deck for sponsor approval

### 4.3 Gate 1 Criteria

Phase 1 is approved when:

- [ ] Project Sponsor signs off on Vision & Value Proposition
- [ ] KPIs are quantified and have named owners
- [ ] Personas have been validated by at least one source of user evidence
- [ ] Top five risks have documented mitigation strategies
- [ ] Budget envelope and target launch window are confirmed

---

## 5. Phase 2 — Requirements & Architecture

Phase 2 turns the validated strategy into precise, testable requirements and a technical foundation. Every requirement here becomes a candidate user story in the build phase.

### 5.1 Software Requirements Specification (SRS)

The SRS is the contract between what we said we'd build and what gets built. It captures both functional and non-functional requirements.

**Functional Requirements**

- Feature inventory with named users and goals
- User stories with acceptance criteria (Gherkin-style: Given/When/Then preferred)
- Business rules and edge cases
- Data inputs, outputs, and validation rules
- Integration requirements (CRM, payment, analytics, marketing automation, etc.)

**Non-Functional Requirements**

- Performance budget — Core Web Vitals targets: LCP < 2.0s mobile, INP < 200ms, CLS < 0.1
- Accessibility — WCAG 2.1 AA conformance is the floor, AAA where reasonable
- Security posture — OWASP Top 10 mitigations, SSL/TLS, auth requirements
- Browser/device support matrix (latest two versions of major evergreen browsers, plus iOS Safari and Android Chrome)
- SLA expectations — uptime, response time, error budgets
- Scalability ceiling — peak traffic and growth projections
- Data retention, residency, and privacy (GDPR, CCPA as applicable)

### 5.2 Information Architecture

- Sitemap — hierarchical map of every page and section
- Content inventory and audit (if migrating from an existing site)
- Taxonomy and labeling system — categories, tags, navigation labels
- User flows — for top 5–10 user tasks
- Card sort results (where ambiguity exists about labels or grouping)

### 5.3 Technical Architecture

- Tech stack selection (front-end framework, back-end language, CMS or headless choice)
- Hosting and infrastructure plan (CDN, edge, scaling strategy, environments)
- Data model and schema design
- Third-party integration map with API contracts
- Security baseline and threat model
- Architecture Decision Records (ADRs) for each significant choice

### 5.4 Content & SEO Strategy (including AI Search)

Modern websites must be planned for two search surfaces in parallel: classic Google organic and AI answer engines. The dominant 2026 framework treats AEO/GEO (Answer Engine / Generative Engine Optimization) as a distinct workstream alongside traditional SEO.

- Keyword research mapped to pillar-and-cluster content architecture
- Page-by-page content matrix with primary keyword, working title, H1/H2 structure, and word-count target
- Schema markup specification (Organization, Product, FAQ, HowTo, Article as applicable) — required for AI citation
- E-E-A-T signal plan — author bios, credentials, citation patterns, named expertise
- Entity authority strategy — what entity does the site represent, what co-mentions support it
- Two-track measurement plan — traditional rankings/clicks AND LLM citation tracking
- Redirect map (for migrations)

### 5.5 AI Integration Strategy

If the site will incorporate AI features (chatbots, personalization, generative content, semantic search), specify them here so requirements ripple into data model, hosting, and content workflow decisions.

- Use case definition with user value and KPI per AI feature
- Data sources, training data, and PII handling
- Human-in-the-loop checkpoints — editorial review for any generated content
- Fallback behavior when AI is unavailable or low-confidence
- Compliance review (data residency, AI-related regulations, model provider terms)

### 5.6 Project Plan & Risk Register

- Master schedule with milestones, dependencies, and named owners
- Resource and budget plan with 10–20% contingency
- Updated risk register with mitigation owners and trigger conditions
- Communications plan — cadence, channels, escalation path

### 5.7 Gate 2 Criteria

- [ ] SRS signed off by Project Sponsor and Tech Lead
- [ ] Architecture document approved by Tech Lead, with ADRs filed
- [ ] IA reviewed and approved by stakeholder group
- [ ] Content matrix complete with named content owners
- [ ] All Phase 1 risks have current status; new risks documented
- [ ] Budget and schedule re-baselined with sponsor approval

---

## 6. Phase 3 — Design

Design translates the locked requirements and IA into visual and interactive form. The discipline here is to progress through fidelity levels deliberately — low-fidelity proves structure, mid-fidelity proves flow, high-fidelity proves visual direction.

### 6.1 Wireframes

- **Low-fidelity.** Grayscale, layout only. Confirms IA is workable on the page. Done with paper or simple Figma blocks.
- **Mid-fidelity.** Real content (no lorem ipsum), annotations, interaction notes. Confirms flows work.
- **High-fidelity.** Visual design applied. Confirms the brand expression and visual hierarchy. Includes responsive breakpoints (mobile, tablet, desktop minimum).

### 6.2 Prototype & Usability Testing

A clickable prototype must be produced before development begins. Test it with at least 5 real users from the target audience. The prototype is the cheapest place to discover that a flow does not work — exponentially cheaper than discovering it in code.

- Test the top 3–5 user tasks identified in Phase 2
- Document findings as a usability report with severity-rated issues
- Resolve all severity-1 issues before exiting Phase 3

### 6.3 Design System

If the site has more than a handful of templates, formalize the design system rather than producing one-off page designs. The system pays for itself the moment a second template is built.

- Design tokens (color, typography, spacing, radii, shadows, motion)
- Component library (atoms, molecules, organisms, templates)
- State variants (default, hover, active, focus, disabled, loading, error)
- Responsive behavior rules
- Accessibility annotations on each component (focus order, ARIA roles, contrast ratios)
- Content guidelines (voice, tone, microcopy patterns)

### 6.4 Design QA Checklist

- [ ] Every wireframe ties back to a Phase 2 user story
- [ ] Every component meets WCAG 2.1 AA contrast minimums (4.5:1 normal text, 3:1 large text and UI controls)
- [ ] Focus states are visible on every interactive element
- [ ] Touch targets are at least 44×44 px on mobile
- [ ] Mobile, tablet, and desktop breakpoints are explicit
- [ ] Empty, loading, and error states are designed for every dynamic component

### 6.5 Gate 3 Criteria

- [ ] All hi-fi designs approved by Project Sponsor and Stakeholder Group
- [ ] Prototype usability testing complete with no open severity-1 issues
- [ ] Design system documented and approved by Tech Lead
- [ ] Accessibility annotations reviewed by Accessibility Specialist
- [ ] Content matrix updated to reflect any IA refinements

---

## 7. Phase 4 — Build (Iterative Execution)

Phase 4 is where the locked Phase 1–3 outputs are translated into working software via agile sprints. The waterfall framing remains — scope, milestones, and budget are fixed at the gate — but day-to-day execution is iterative.

### 7.1 Sprint 0 (One-Time Setup)

Before feature work begins, Sprint 0 establishes the scaffolding the rest of the build runs on. No production user stories are committed in Sprint 0; its only goal is to make every subsequent sprint efficient.

1. Convert SRS, sitemap, and high-fidelity designs into a sized, prioritized product backlog with acceptance criteria on every story.
2. Set up source control with branch protection rules (main protected, PRs require review and passing CI).
3. Stand up dev, staging, and production environments. Configure secrets management.
4. Configure CI pipeline: lint, typecheck, unit tests, accessibility checks, build verification — all running on every pull request.
5. Establish preview environments per branch (Vercel, Netlify, or equivalent) so stakeholders can review work in progress without blocking main.
6. Define and document the team's Definition of Done.
7. Confirm sprint cadence and book all ceremonies on the team calendar for the duration of the build phase.

> **Definition of Done — recommended baseline**
>
> Code reviewed and approved by at least one peer • Unit tests written and passing • Automated accessibility checks passing • Acceptance criteria met • Deployed to staging • QA tested on staging • Documentation updated • Product Owner has accepted the story

### 7.2 Sprint Cadence

Sprints run **two weeks** by default. Three- or four-week sprints are acceptable for application-heavy or e-commerce builds where stories are large and integration-heavy. Once chosen, the cadence is fixed for the entire build phase.

| Ceremony | When | Who Attends | Output |
|---|---|---|---|
| Sprint Planning | Day 1 of sprint | Full team + Product Owner | Sprint goal, committed backlog, task breakdown |
| Daily Standup | Same time each day, 15 min | Full team | Progress, blockers, day's plan |
| Backlog Refinement | Mid-sprint, ~1 hr | Full team + Product Owner | Refined and sized upcoming stories |
| Three Amigos | As needed during refinement | Business + Dev + QA (+ UX/a11y as needed) | Clarified acceptance criteria |
| Sprint Review / Demo | Last day of sprint | Full team + Stakeholders | Working software demoed; feedback captured |
| Sprint Retrospective | After review, team only | Full team | 1–3 process improvements for next sprint |

### 7.3 Continuous Quality

Quality is built throughout the sprint, not inspected in at the end. Every pull request is gated by the following automated and manual checks.

- Unit tests for new code (coverage floor defined in Definition of Done)
- Integration tests for new endpoints, services, or third-party integrations
- Automated accessibility scan (Axe, Lighthouse) — must pass at PR level
- Linting and type-checking pass
- Manual code review by at least one peer
- Visual regression check (Percy, Chromatic, or equivalent) where the design system is in play
- End-to-end tests for critical user flows (Playwright or Cypress) — run on staging post-deploy

### 7.4 User Acceptance Testing (UAT)

UAT runs concurrent with the sprint — stakeholders test completed stories on staging before each sprint review. This produces tight feedback loops and avoids stakeholders seeing the product cold at launch.

- UAT environment must mirror production closely; data is refreshed before each cycle
- Acceptance criteria from refinement form the test basis — UAT is not a free-form exploration
- UAT does not duplicate the QA regression suite — its job is the user perspective
- Stakeholder UAT availability is booked in advance during Sprint 0 — never assumed
- Defects found in UAT are logged, severity-rated, and triaged into the next sprint

### 7.5 Change Control During Build

Once Phase 3 is approved, scope is locked. Any change request — whether from a stakeholder or discovered during build — runs through formal change control. The discipline matters because hybrid projects fail most often when scope quietly inflates inside sprints.

| Tier | Definition | Process |
|---|---|---|
| **Minor** | Cosmetic, within sprint capacity, no scope impact | PM logs in change register; team absorbs; review at retro |
| **Moderate** | New work that requires displacing committed scope | PM + Product Owner agree on swap; explicit trade-off documented; sponsor notified |
| **Major** | Materially changes scope, schedule, or budget | Formal Change Request → Change Control Board (PM, Tech Lead, Sponsor) → written approval → re-baseline |

> **Trade-off transparency**
>
> Every Moderate or Major change must explicitly name what existing scope is displaced or what schedule/budget impact is accepted. "We'll fit it in" is the most common path to scope creep — never accept that framing.

### 7.6 Phase 4 Exit Criteria

- [ ] All in-scope user stories accepted by Product Owner
- [ ] Zero open P0 (critical) or P1 (high) defects
- [ ] Automated test suite passing in CI
- [ ] Documentation (README, deployment guide, technical architecture) up to date
- [ ] Tech Lead signs off that the build is ready for hardening

---

## 8. Phase 5 — Pre-Launch Hardening

The hardening sprint (typically 1–2 weeks) is dedicated to launch readiness rather than new feature work. No new stories are added. The team's only job is to verify that every quality, performance, accessibility, security, and SEO requirement is met.

### 8.1 Functional & Cross-Browser QA

- [ ] Final pass against the browser/device support matrix on real devices (emulators miss things)
- [ ] Critical user flows verified end-to-end on staging
- [ ] All defects triaged: P0/P1 fixed; P2/P3 backlogged with sponsor acknowledgment
- [ ] Form submissions, third-party integrations, and webhooks verified

### 8.2 Accessibility (WCAG 2.1 AA)

- [ ] Automated audit using Axe DevTools and Lighthouse — zero violations on key templates
- [ ] Manual screen reader pass with NVDA (Windows) and VoiceOver (macOS/iOS)
- [ ] Keyboard-only navigation review across every interactive surface
- [ ] Color contrast spot checks at full zoom and at 200%
- [ ] Conformance statement drafted for the launched site

### 8.3 Performance

- [ ] Core Web Vitals verified on real devices: LCP < 2.0s mobile, INP < 200ms, CLS < 0.1
- [ ] Lighthouse mobile score ≥ 90 on key templates
- [ ] Image optimization: modern formats (WebP, AVIF), responsive sizes, lazy loading
- [ ] Font loading optimized (preload, `font-display: swap`)
- [ ] CDN caching headers verified
- [ ] Third-party script audit — every script accounted for; tag manager used as the central control

### 8.4 Security

- [ ] SSL/TLS configured; HSTS enabled
- [ ] Security headers set (CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy)
- [ ] Rate limiting on authentication and form endpoints
- [ ] Dependency vulnerability scan clean (npm audit, Snyk, or equivalent)
- [ ] OWASP Top 10 review completed for any transactional flows
- [ ] Penetration testing for sites handling payments or sensitive data

### 8.5 SEO Baseline

- [ ] `robots.txt` configured; `sitemap.xml` generated and submitted
- [ ] Canonical tags on every page
- [ ] Structured data validated against Schema.org and Google Rich Results Test
- [ ] Open Graph and Twitter Card tags on every page
- [ ] 301 redirect map in place and tested for any URL changes from the legacy site
- [ ] Internal linking audited for the pillar/cluster architecture

### 8.6 Analytics Verification

> **Critical:** do not change analytics instrumentation on launch day. GA4 and conversion goals must be live and producing baseline data well before launch — typically four weeks ahead.

- [ ] GA4 (or chosen analytics) verified firing across page types
- [ ] Conversion goals configured and tested
- [ ] Server-side tagging configured if the project requires it
- [ ] Heatmap/session replay tool installed (Hotjar, Microsoft Clarity, Contentsquare)
- [ ] Search Console and Bing Webmaster property verified for the launch domain

### 8.7 Launch Readiness Documentation

- [ ] Deployment runbook with step-by-step instructions and named owners
- [ ] Rollback plan with explicit triggers and steps
- [ ] DNS cutover plan (TTLs lowered 24–48 hours in advance)
- [ ] Communications plan: who is informed, when, by what channel
- [ ] On-call schedule for the 24 hours after go-live

### 8.8 Gate 5 Criteria

- [ ] All checklist items above complete and signed off by their named owner
- [ ] Sponsor signs the Launch Authorization Form
- [ ] Rollback plan rehearsed at least once on staging

---

## 9. Phase 6 — Launch

Launch is a coordinated event, not an act of faith. The runbook is followed step by step, with explicit go/no-go checkpoints.

### 9.1 Deployment Strategy

| Strategy | When to Use | Risk |
|---|---|---|
| **Big Bang** | Low-stakes marketing or brochure sites with minimal traffic risk | Rollback requires full revert; problems impact 100% of users immediately |
| **Phased Rollout** (5% → 25% → 50% → 100%) | Default for most production sites; supported by modern CDN/edge platforms | Catches problems before full exposure; requires platform support |
| **Blue-Green** | High-traffic, transactional, or zero-downtime requirement sites | Two environments; instant cutover and rollback; higher infra cost |

### 9.2 Day-of Launch Runbook (Standard Template)

1. **T-24h:** Lower DNS TTL. Confirm on-call schedule. Communicate go-live time to all stakeholders.
2. **T-2h:** Final smoke test on production-equivalent staging. Verify monitoring and alerting are active.
3. **T-1h:** Final go/no-go meeting (Sponsor, PM, Tech Lead, DevOps). Decision logged.
4. **T-0:** Execute deployment per chosen strategy. Begin traffic ramp if phased.
5. **T+15min:** Smoke test on production. Verify analytics firing, key flows working, no spike in error rates.
6. **T+1h:** Status check across stakeholders. Decision: continue ramp or rollback.
7. **T+24h:** Hypercare review. Top issues triaged. First post-launch metrics captured.

### 9.3 Communications Plan

- **Internal:** company-wide announcement on launch confirmation
- **Customer:** pre-launch teaser, launch announcement, follow-up over 1–2 weeks
- **Stakeholders:** real-time launch chat (dedicated Slack channel or equivalent)
- **Status page:** any planned downtime communicated in advance

### 9.4 Gate 6 Criteria (Launch Complete)

- [ ] Site live on production domain with 100% traffic
- [ ] Monitoring shows error rates within tolerance
- [ ] Conversion events firing correctly
- [ ] No P0 issues open
- [ ] Sponsor formally accepts the launch

---

## 10. Phase 7 — Post-Launch (Stabilize → Measure → Optimize)

Launch is the start of the optimization phase, not its end. The post-launch period is structured into three deliberate sub-phases that compound into long-term performance gains.

### 10.1 Stabilize (Weeks 1–4)

The first month after launch focuses on triaging real-world issues that didn't surface in QA and stabilizing the operational baseline.

- Daily monitoring of error rates, performance, and conversion baseline
- Hotfix queue managed by the PM with daily standups
- Search Console reviewed daily for crawl errors, redirect issues, indexing problems
- 30-day warranty period — defects directly attributable to the build are resolved at no incremental cost
- First post-launch retrospective with full project team at end of week 4

### 10.2 Measure (Weeks 4–8)

Once traffic patterns settle (post-launch novelty fades around week 4), establish stable baselines and run diagnostic sweeps to identify the highest-leverage optimization opportunities.

- Establish post-launch baselines for traffic, conversion, engagement, Core Web Vitals (real-user metrics, not lab)
- Heatmap and session-recording sweep on the top 5–10 templates
- On-site survey or exit-intent feedback for qualitative input
- AI search citation baseline — manual prompt testing across ChatGPT, Perplexity, Gemini
- Compare against pre-launch baselines; document wins and regressions
- Produce a prioritized optimization backlog

### 10.3 Optimize (Ongoing)

From week 8 forward, the site enters continuous optimization. The dominant 2026 framework runs monthly experimentation cycles: hypothesis → test → implement → iterate.

1. **Hypothesis.** Form a hypothesis from triangulated quantitative (GA4) and qualitative (Hotjar/Clarity) data.
2. **Test.** Run an A/B test for 2–4 weeks until statistical significance. Use feature flags for higher-stakes server-side experiments.
3. **Implement.** Ship the winner permanently. If the test is inconclusive or the control wins, document the learning.
4. **Iterate.** Insights from each test inform the next hypothesis. The flywheel compounds over time.

Industry leaders are moving from a few large quarterly tests to dozens of smaller monthly experiments, with AI-assisted prioritization of which pages and elements to test next. Plan the cadence to be continuous rather than episodic.

### 10.4 Continuous Improvement Cadence

| Cadence | Activity |
|---|---|
| **Daily** | Error rate / uptime monitoring; conversion baseline check |
| **Weekly** | Performance & Core Web Vitals review; in-flight experiment status |
| **Monthly** | Launch new experiments; review retired experiments; SEO/AEO ranking review |
| **Quarterly** | Strategic roadmap review against KPIs; competitive re-scan; tech debt prioritization |
| **Annually** | Full content audit; design system audit; security & dependency review; accessibility re-audit |

---

## 11. Change Control

Change control governs how scope, schedule, and budget are modified after a phase gate has been approved. Every change is logged, classified, evaluated for impact, and approved at the appropriate level before any work begins.

### 11.1 Change Request Workflow

1. Anyone can submit a Change Request (CR) — stakeholders, team members, or external users.
2. PM logs the CR in the change register and acknowledges within one business day.
3. PM, Tech Lead, and BA assess impact (effort, schedule, budget, risk, cross-cutting concerns).
4. PM classifies as Minor / Moderate / Major (see Section 7.5).
5. Decision is made at the appropriate level: PM (Minor), PO + PM (Moderate), Change Control Board (Major).
6. Approved changes are added to the backlog or trigger a re-baseline. Rejected changes are documented with rationale.
7. Outcome is communicated to the requester.

### 11.2 Standing Change Control Board (CCB)

Convened only for Major changes. Standing membership: Project Sponsor, Project Manager, Tech Lead. Optional: Business Analyst, Stakeholder representative. Decisions are made by Sponsor and recorded in the change register.

---

## 12. Standard Deliverables Index

Every project produces this set of deliverables unless the sponsor explicitly waives one in writing.

| Phase | Deliverable | Owner | Approver |
|:-:|---|---|---|
| 1 | Vision & Value Proposition | BA | Sponsor |
| 1 | Personas (3–5) | UX Designer | Sponsor |
| 1 | Competitive Analysis | BA / SEO Lead | Sponsor |
| 1 | KPI & Success Metrics | PM | Sponsor |
| 1 | Risk Register (initial) | PM | Sponsor |
| 2 | SRS (Functional + Non-Functional) | BA | Sponsor + Tech Lead |
| 2 | Sitemap & IA | UX Designer | Sponsor |
| 2 | Technical Architecture + ADRs | Tech Lead | Sponsor |
| 2 | Content Matrix & SEO/GEO Plan | Content Lead + SEO Lead | Sponsor |
| 2 | Master Schedule & Budget | PM | Sponsor |
| 3 | Wireframes (lo, mid, hi) | UX Designer | Sponsor |
| 3 | Clickable Prototype + Usability Report | UX Designer | Sponsor |
| 3 | Design System | UX Designer | Tech Lead |
| 4 | Working Software per Sprint | Dev Team | Product Owner |
| 4 | Sprint Review Notes & Demos | PM | Stakeholders |
| 4 | Updated Documentation (README, ADRs) | Tech Lead | — |
| 5 | Pre-Launch QA Sign-off | QA Lead | Sponsor |
| 5 | Accessibility Conformance Statement | A11y Specialist | Sponsor |
| 5 | Deployment Runbook & Rollback Plan | DevOps | Tech Lead |
| 5 | Launch Authorization Form | PM | Sponsor |
| 6 | Launch Communications | PM | Sponsor |
| 6 | Go-Live Confirmation | DevOps | Sponsor |
| 7 | 30-Day Stabilization Report | PM | Sponsor |
| 7 | Post-Launch Baseline Report | Analytics / SEO Lead | Sponsor |
| 7 | Quarterly Optimization Report | PM + CRO Lead | Sponsor |

---

## 13. Phase Gate Matrix

Single-page reference summarizing every gate's pass criteria. The PM uses this checklist at every gate review.

| Gate | Phase | Criteria for Approval |
|:-:|---|---|
| **1** | Discovery & Strategy | Sponsor signs Vision & Value Proposition · KPIs quantified with named owners · Personas validated by user evidence · Top-5 risks have mitigations · Budget envelope and target launch window confirmed |
| **2** | Requirements & Architecture | SRS signed by Sponsor + Tech Lead · Architecture approved with ADRs filed · IA approved by stakeholders · Content matrix complete with named owners · Risks updated; budget and schedule re-baselined |
| **3** | Design | Hi-fi designs approved by Sponsor + stakeholders · Prototype usability test complete; no severity-1 issues · Design system approved by Tech Lead · A11y annotations reviewed · Content matrix updated for any IA refinements |
| **4** | Build | All in-scope user stories accepted · Zero P0/P1 defects open · CI suite passing · Documentation up to date · Tech Lead signs build ready for hardening |
| **5** | Pre-Launch Hardening | Functional QA, a11y, performance, security, SEO, analytics all complete · Rollback plan rehearsed · Sponsor signs Launch Authorization |
| **6** | Launch | Live on production with 100% traffic · Error rates within tolerance · Conversion events firing · No P0 issues · Sponsor accepts launch |
| **7** | Post-Launch | 30-day stabilization complete (recurring gate) · Baseline report delivered · Optimization backlog prioritized · Quarterly review cadence active |

---

## 14. Tools & Tech Stack Reference

Standard tool categories for our website projects. Specific products are guidance — substitute as appropriate for the project, but every category should be filled.

| Category | Purpose | Recommended |
|---|---|---|
| Project & Issue Management | Backlog, sprints, change register | Jira, Linear, Asana |
| Documentation | SRS, ADRs, runbooks, knowledge base | Confluence, Notion, GitBook |
| Design | Wireframes, prototypes, design system | Figma (primary), FigJam for IA |
| Source Control | Code repository, code review | GitHub, GitLab |
| CI/CD | Automated build, test, deploy | GitHub Actions, CircleCI |
| Hosting | Production hosting, CDN, edge | Vercel, Netlify, Cloudflare; AWS/Azure for complex apps |
| CMS | Content management | Headless: Sanity, Contentful, Strapi · Traditional: WordPress, Drupal |
| Analytics | Quantitative behavior | GA4 (with server-side tagging) |
| Behavior Analytics | Heatmaps, session replay | Hotjar, Microsoft Clarity (free), Contentsquare |
| Experimentation | A/B and feature-flag testing | VWO, Optimizely, GrowthBook, PostHog |
| Performance Monitoring | Real-user monitoring | Google CrUX, SpeedCurve, Sentry Performance |
| Error Monitoring | Production error tracking | Sentry, Datadog, Rollbar |
| Accessibility Testing | Automated and manual a11y | Axe DevTools, Lighthouse, NVDA, VoiceOver |
| Cross-Browser Testing | Real-device testing | BrowserStack, Sauce Labs |
| E2E Testing | Critical-flow automation | Playwright, Cypress |
| SEO / GEO Tools | Keyword, ranking, AI-citation tracking | Ahrefs, Semrush, Search Console, Profound |

---

## 15. Anti-Patterns to Avoid

Failure modes the industry consistently observes. Each one is preventable with discipline.

- **Skipping or rushing discovery.** The single most reliable predictor of failure. No exceptions for "we already know what we want."
- **Documentation drift.** Specs become stale and the team relies on tribal knowledge. Treat docs as living artifacts updated alongside code.
- **Sprint demos without stakeholders.** Defeats the entire purpose of the demo. If stakeholders can't attend, reschedule or escalate.
- **Skipping retrospectives.** The cheapest way to compound velocity. First ceremony cut when schedules slip — and the most damaging.
- **"We'll fit it in" change handling.** Verbal scope absorption. Always log, classify, and document trade-offs.
- **End-loaded UAT.** Stakeholders see the product cold and produce a flood of late feedback. Run UAT per-sprint or at minimum mid-build.
- **Changing analytics on launch day.** Makes it impossible to tell whether post-launch shifts are real or instrumentation noise. Set up GA4 weeks ahead.
- **Treating launch as the finish line.** The redesign investment underperforms without a stabilize → measure → optimize plan.
- **Pure waterfall execution.** No working software until the end means no early course correction. Hybrid execution exists for a reason.
- **"Agilefall."** Going through agile motions while executing rigidly. Ceremonies without authority to act on feedback are theater.
- **Ignoring AI search.** Optimizing only for Google in 2026 leaves a growing share of discovery on the table. Plan AEO/GEO from Phase 2 forward.
- **Fully automated AI content.** Tends to underperform and risks E-E-A-T penalties. AI-assisted, human-verified is the durable pattern.

---

## 16. Glossary

| Term | Definition |
|---|---|
| **ADR** | Architecture Decision Record — short document capturing a significant technical decision and its rationale |
| **AEO / GEO / LLMO** | Answer Engine / Generative Engine / Large Language Model Optimization — disciplines for being cited by AI search |
| **BA** | Business Analyst |
| **CCB** | Change Control Board — approval body for Major change requests |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build-test-deploy pipeline |
| **Core Web Vitals** | Google's user-experience performance metrics: LCP, INP, CLS |
| **CR** | Change Request — formal request to modify scope, schedule, or budget |
| **CRO** | Conversion Rate Optimization — discipline of improving the share of visitors who take a desired action |
| **DoD** | Definition of Done — team's checklist for considering a story complete |
| **E-E-A-T** | Experience, Expertise, Authoritativeness, Trustworthiness — Google quality signals |
| **Hi-fi / Lo-fi** | High-fidelity / Low-fidelity — the level of polish on a wireframe or prototype |
| **IA** | Information Architecture — how content is organized, labeled, and navigated |
| **INP** | Interaction to Next Paint — Core Web Vital measuring responsiveness |
| **LCP** | Largest Contentful Paint — Core Web Vital measuring loading performance |
| **P0–P3** | Defect priority: P0 critical, P1 high, P2 medium, P3 low |
| **PM** | Project Manager |
| **PO** | Product Owner — backlog priority authority during build |
| **RUM** | Real-User Monitoring — performance data from actual visitors, not synthetic tests |
| **SRS** | Software Requirements Specification — primary requirements document |
| **UAT** | User Acceptance Testing — stakeholder testing against acceptance criteria |
| **WCAG** | Web Content Accessibility Guidelines — international accessibility standard |

---

*End of procedure.*
