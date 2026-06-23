# AIPGF Artifact Catalog v1.0

Status: Approved

Depends On:

* AIPGF Meta-Specification v1.0
* AIPGF Interview Engine v1.0

Purpose:

Definir o catálogo oficial de artefatos suportados pelo framework, suas dependências, obrigatoriedade, responsáveis e impacto na cobertura.

---

# 1. Artifact Classification

Todos os artefatos pertencem a uma categoria.

Categorias:

* Strategy
* Product
* UX
* Domain
* Data
* Architecture
* APIs
* Security
* Delivery
* AI Governance

---

# 2. Artifact Metadata Contract

Todo artefato deve possuir:

```yaml
artifact:
  id:
  name:
  category:
  owner:
  status:
  version:
  dependencies:
  mandatory:
  coverage_weight:
```

---

# 3. Strategy Artifacts

## Product Vision

Mandatory: Yes

Dependencies:

* None

Owner:

* Human

Coverage Weight:
10

---

## Product Positioning

Mandatory: Yes

Dependencies:

* Product Vision

Coverage Weight:
10

---

## Product Principles

Mandatory: Yes

Dependencies:

* Product Vision

Coverage Weight:
10

---

## Success Metrics

Mandatory: Yes

Dependencies:

* Product Vision

Coverage Weight:
10

---

# 4. Product Artifacts

## Personas

Mandatory: Yes

Dependencies:

* Product Vision

Coverage Weight:
10

---

## User Journey Map

Mandatory: Yes

Dependencies:

* Personas

Coverage Weight:
10

---

## PRD

Mandatory: Yes

Dependencies:

* Product Vision
* Personas

Coverage Weight:
20

---

## Business Rules Catalog

Mandatory: Yes

Dependencies:

* PRD

Coverage Weight:
20

---

## Ubiquitous Language

Mandatory: Yes

Dependencies:

* DDD

Coverage Weight:
10

---

# 5. UX Artifacts

## Screen Catalog

Mandatory: Yes

Dependencies:

* PRD

Coverage Weight:
15

---

## Component Catalog

Mandatory: Yes

Dependencies:

* Screen Catalog

Coverage Weight:
15

---

## Design System Spec

Mandatory: Yes

Dependencies:

* Component Catalog

Coverage Weight:
15

---

# 6. Domain Artifacts

## DDD

Mandatory: Yes

Dependencies:

* PRD

Coverage Weight:
20

---

## Context Map

Mandatory: Yes

Dependencies:

* DDD

Coverage Weight:
10

---

## Aggregate Map

Mandatory: Yes

Dependencies:

* DDD

Coverage Weight:
10

---

## Event Model

Mandatory: Yes

Dependencies:

* DDD

Coverage Weight:
20

---

# 7. Data Artifacts

## Data Model

Mandatory: Yes

Dependencies:

* DDD

Coverage Weight:
20

---

## Analytics Model

Mandatory: Yes

Dependencies:

* Event Model

Coverage Weight:
10

---

## Reporting Model

Mandatory: Yes

Dependencies:

* Analytics Model

Coverage Weight:
10

---

# 8. Architecture Artifacts

## Technical Proposal

Mandatory: Yes

Dependencies:

* DDD

Coverage Weight:
15

---

## ADR Catalog

Mandatory: Yes

Dependencies:

* Technical Proposal

Coverage Weight:
20

---

## Architecture Principles

Mandatory: Yes

Dependencies:

* ADR Catalog

Coverage Weight:
10

---

# 9. API Artifacts

## API Design Guidelines

Mandatory: Yes

Dependencies:

* Technical Proposal

Coverage Weight:
15

---

## OpenAPI Contract

Mandatory: Yes

Dependencies:

* API Design Guidelines

Coverage Weight:
20

---

## Error Catalog

Mandatory: Yes

Dependencies:

* OpenAPI

Coverage Weight:
10

---

# 10. Security Artifacts

## Security Guidelines

Mandatory: Yes

Dependencies:

* Technical Proposal

Coverage Weight:
15

---

## Threat Model

Mandatory: Yes

Dependencies:

* Security Guidelines

Coverage Weight:
20

---

## Compliance Model

Mandatory: Conditional

Coverage Weight:
10

Condition:
Only when regulated environments exist.

---

# 11. Delivery Artifacts

## Product Backlog

Mandatory: Yes

Dependencies:

* PRD

Coverage Weight:
15

---

## Roadmap

Mandatory: Yes

Dependencies:

* Product Backlog

Coverage Weight:
10

---

## Definition of Done

Mandatory: Yes

Dependencies:

* Roadmap

Coverage Weight:
15

---

## Testing Strategy

Mandatory: Yes

Dependencies:

* DoD

Coverage Weight:
15

---

## Release Strategy

Mandatory: Yes

Dependencies:

* Roadmap

Coverage Weight:
10

---

# 12. AI Governance Artifacts

## AI Development Spec

Mandatory: Yes

Dependencies:

* ADR Catalog

Coverage Weight:
15

---

## AI Agent Charter

Mandatory: Yes

Dependencies:

* AI Development Spec

Coverage Weight:
15

---

## AI Decision Matrix

Mandatory: Yes

Dependencies:

* AI Agent Charter

Coverage Weight:
20

---

## AI Review Checklist

Mandatory: Yes

Dependencies:

* AI Decision Matrix

Coverage Weight:
15

---

## AI Escalation Matrix

Mandatory: Yes

Dependencies:

* AI Decision Matrix

Coverage Weight:
15

---

# 13. Dependency Validation Rules

Nenhum artefato pode ser criado antes de todas as dependências obrigatórias.

---

# 14. Artifact States

Draft
↓
Review
↓
Approved
↓
Versioned
↓
Deprecated

---

# 15. Artifact Completeness Rules

Um artefato é considerado completo quando:

* Todas as seções obrigatórias existem.
* Todas as dependências foram satisfeitas.
* Cobertura máxima do artefato foi atingida.
* Status = Approved.
