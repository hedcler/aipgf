# AIPGF Coverage Model v1.0

Status: Approved

Depends On:

* Meta-Specification
* Interview Engine
* Artifact Catalog

Purpose:

Medir objetivamente a prontidão de um produto para execução por agentes de IA.

---

# 1. Coverage Formula

Coverage Score:

```text
Coverage =
Σ Artifact Score
/
Σ Maximum Possible Score
```

Resultado:

0–100%

---

# 2. Area Coverage

Cada área possui score próprio.

## Strategy

Artefatos:

* Vision
* Positioning
* Principles
* Metrics

Meta:

100%

---

## Product

Artefatos:

* Personas
* Journeys
* PRD
* Rules

Meta:

100%

---

## UX

Artefatos:

* Screen Catalog
* Component Catalog
* Design System

Meta:

100%

---

## Domain

Artefatos:

* DDD
* Context Map
* Aggregate Map
* Event Model

Meta:

100%

---

## Data

Artefatos:

* Data Model
* Analytics Model
* Reporting Model

Meta:

100%

---

## Architecture

Artefatos:

* Technical Proposal
* ADR Catalog
* Principles

Meta:

100%

---

## APIs

Artefatos:

* API Guidelines
* OpenAPI
* Error Catalog

Meta:

100%

---

## Security

Artefatos:

* Security Guidelines
* Threat Model

Meta:

100%

---

## Delivery

Artefatos:

* Backlog
* Roadmap
* DoD
* Testing
* Release

Meta:

100%

---

## AI Governance

Artefatos:

* Development Spec
* Charter
* Decision Matrix
* Review Checklist
* Escalation Matrix

Meta:

100%

---

# 3. Maturity Levels

## Level 0

Coverage:

0–30%

State:

Idea

---

## Level 1

Coverage:

31–60%

State:

Discovery

---

## Level 2

Coverage:

61–80%

State:

Specification

---

## Level 3

Coverage:

81–90%

State:

MVP Ready

---

## Level 4

Coverage:

91–99%

State:

Controlled Delivery

---

## Level 5

Coverage:

100%

State:

Autonomous Delivery

---

# 4. Coverage Gates

## Discovery Gate

Requirements:

Strategy ≥ 60%

Product ≥ 40%

---

## Specification Gate

Requirements:

Global ≥ 80%

---

## Development Gate

Requirements:

Global ≥ 90%

No critical artifact missing.

---

## Autonomous Delivery Gate

Requirements:

All areas = 100%

No mandatory artifact missing.

No dependency violation.

---

# 5. Drift Detection

A product enters drift state when:

* Approved artifact becomes outdated.
* Dependency becomes invalid.
* Architecture diverges from ADRs.
* Product diverges from PRD.

---

# 6. Coverage Regression

Coverage must never decrease silently.

Every change must produce:

* Previous score
* New score
* Impact report

---

# 7. Governance Rule

No product may claim:

"Ready for Autonomous Delivery"

unless:

```yaml
strategy: 100
product: 100
ux: 100
domain: 100
data: 100
architecture: 100
apis: 100
security: 100
delivery: 100
ai_governance: 100
global: 100
```

---

# 8. Success Definition

AIPGF is successful when:

* Products consistently reach 100% coverage.
* AI agents operate with minimal escalation.
* Architectural drift remains near zero.
* Product drift remains near zero.
* New products can be created through the same process repeatedly.
