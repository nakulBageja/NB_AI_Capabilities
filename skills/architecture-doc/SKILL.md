---
name: architecture-doc
description: Standard for the architecture design document each engineer maintains for their own area (application, data platform, analytics), based on arc42, the C4 model and Architecture Decision Records. Use when starting work on an area, when making a significant design decision, or whenever a change alters structure, interfaces, deployment or quality attributes.
---

# Architecture Design Document

Each engineer owns one living architecture document for their area. It describes the system **as built**, explains why, and is kept in step with the code.

Based on: **arc42** (structure), **C4 model** (diagrams), **Architecture Decision Records** (decisions), **ISO/IEC/IEEE 42010** (views address stakeholder concerns), **ISO/IEC 25010** (quality attributes), **AWS Well-Architected** (review lens).

## Location

Use the location given by the task. If none is given:

```
docs/architecture/<area>.md
docs/architecture/<area>/adr/NNNN-short-title.md
```

`<area>` is the engineer's area, e.g. `application`, `data-platform`, `analytics`.

## Rules

1. **Living document.** Update it in the same change as the code it describes. A change that alters structure, interfaces, deployment, data or quality attributes without updating the doc is not done.
2. **As built, not as hoped.** Record what exists; put planned work under Risks & technical debt.
3. **Show your interfaces.** List every interface to other areas (APIs, schemas, events, tables) with owner and contract location.
4. **Diagrams as code.** Mermaid (or PlantUML) in the Markdown file so diagrams are versioned and reviewable.
5. **Concise.** Prefer diagrams and tables to prose. Write "N/A — reason" rather than deleting a section.
6. **Header.** Owner, status, last reviewed date, links to requirements/design inputs.
7. **Review** against the six AWS Well-Architected pillars at each milestone (first release, major change); record findings in Risks.

## Template (full — application and data platform areas)

```markdown
# <Area> — Architecture

Owner: <role> · Status: <draft|current> · Last reviewed: <YYYY-MM-DD> · Inputs: <links>

## 1. Goals and quality requirements
- What this area does (3–5 bullets) and the requirements it serves
- Top 3–5 quality priorities (ISO 25010: e.g. security, reliability, performance efficiency, maintainability)

## 2. Constraints
- Technical, organisational, regulatory, budget, deadlines

## 3. Context and scope  (C4 level 1)
- System context diagram: users, this area, other areas, external systems
- Interface table: interface | direction | protocol/format | owner | contract location

## 4. Solution strategy
- Key technology choices and patterns, each linked to an ADR

## 5. Building blocks  (C4 levels 2–3)
- Container diagram (apps, functions, data stores, queues)
- Component breakdown for the important containers; code layout (folders → responsibilities)

## 6. Runtime view
- Sequence diagrams for the 2–4 most important scenarios, including one failure path

## 7. Deployment view
- Environments (dev, prod), accounts/regions, infrastructure-as-code location, CI/CD pipeline stages, rollback

## 8. Cross-cutting concepts
- Security (authn/authz, secrets, encryption), observability (logs, metrics, alarms),
  error handling and retries, data handling (validation, retention, personal data), configuration

## 9. Architecture decisions
- ADR index: number | title | status | date

## 10. Quality scenarios and SLOs
- Measurable targets: e.g. "p95 API latency < 500 ms at N req/min", "pipeline data fresh within 1 h", availability, RPO/RTO

## 11. Risks and technical debt
- Risk/debt | impact | mitigation or plan | owner

## 12. Glossary
```

## Light template (analytics area)

```markdown
# Analytics — Design

Owner · Status · Last reviewed · Inputs

## 1. Questions and audiences
## 2. Metric definitions   (metric | formula | filters | grain | time window | source | owner)
## 3. Sources and lineage  (diagram: source tables → transformations/queries → reports/dashboards)
## 4. Refresh and delivery (schedule, where reports/dashboards live, who receives them)
## 5. Data quality checks and reconciliations
## 6. Decisions            (ADR index)
## 7. Caveats, risks and known gaps
```

## Architecture Decision Records

Write an ADR for any decision that is costly to reverse or that others will ask "why?" about (technology choice, data store, interface contract, security approach, trade-off between quality attributes).

```markdown
# NNNN. <Decision title>

Status: proposed | accepted | superseded by NNNN · Date: <YYYY-MM-DD> · Deciders: <roles>

## Context
The problem and forces (requirements, constraints, quality priorities).

## Options considered
1. <Option> — pros / cons
2. <Option> — pros / cons

## Decision
The chosen option and why.

## Consequences
What becomes easier, what becomes harder, follow-up work, risks.
```

- One decision per ADR; numbered sequentially; never edited after acceptance — supersede it with a new ADR.

## Done checklist

- [ ] Doc exists at the agreed location with header filled in
- [ ] Every section filled or marked "N/A — reason"
- [ ] Context and container diagrams match the deployed system
- [ ] All interfaces to other areas listed with contract locations
- [ ] ADR written for each significant decision in this change
- [ ] Quality targets measurable; risks and debt current
- [ ] Updated in the same change as the code
