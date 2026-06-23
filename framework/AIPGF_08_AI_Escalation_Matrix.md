# AIPGF AI Escalation Matrix v1.0

Status: Approved  
Framework: AI Product Genesis Framework  
Category: AI Governance

## 1. Purpose

Define when AI agents must continue, document, ask for review, request human decision, open ADR, or block delivery.

## 2. Escalation Levels

### Level 0 — Continue
AI may proceed.

Criteria:
- local decision
- reversible
- low risk
- no contract impact
- no domain impact
- no architecture impact
- no security impact

### Level 1 — Document
AI may proceed but must document.

Use when:
- local convention created
- implementation detail clarified
- minor technical note useful
- additional test strategy chosen

### Level 2 — Ask for Review
AI may propose but requires review.

Use when:
- affects a module
- affects internal API
- affects local UX
- creates reusable component
- creates simple migration
- changes validation behavior

### Level 3 — Human Decision Required
AI must stop and request human decision.

Use when:
- requirement ambiguous
- business rule missing
- scope unclear
- product behavior changes
- financial rule affected
- personal data affected
- compliance impact possible

### Level 4 — ADR Required
AI must stop and propose ADR.

Use when:
- new infrastructure
- new database
- new queue/cache/search
- new cloud service
- new architecture pattern
- stack change
- deployment strategy change
- multi-tenancy change
- security architecture change

### Level 5 — Blocker
AI must block merge/release.

Use when:
- security vulnerability critical
- tenant isolation missing
- private endpoint without authentication
- sensitive data exposed
- compliance violation
- destructive migration unsafe
- data loss possible
- ADR explicitly violated
- PRD explicitly violated

## 3. Escalation Triggers

### Product
Escalate Level 3 when:
- new persona needed
- feature outside PRD needed
- MVP scope changes
- success metric changes
- monetization changes
- user journey changes

### Domain
Escalate Level 3 or 4 when:
- new central entity needed
- new bounded context needed
- business rule missing
- invariant unclear
- event model incomplete
- lifecycle rule changes

### Data
Escalate Level 3 when:
- new required column
- new table
- sensitive data storage
- retention changes
- hard delete proposed
- destructive migration

Escalate Level 4 if data architecture changes.

### API
Escalate Level 2 or 3 when:
- new endpoint needed
- public contract changes
- versioning needed
- error catalog incomplete
- integration appears

### UX
Escalate Level 2 or 3 when:
- new screen not cataloged
- primary navigation changes
- critical flow changes
- design system lacks component
- accessibility cannot be met

### Architecture
Escalate Level 4 when:
- new technology
- new runtime
- new framework
- new managed service
- cache/queue/search introduced
- deployment changes

### Security
Escalate Level 5 when:
- auth missing
- authz only frontend
- tenant isolation missing
- secret exposed
- sensitive data logged
- upload unvalidated
- admin bypass proposed

### Compliance
Escalate Level 3 or 5 when:
- LGPD impact unclear
- retention changes
- audit removed
- anonymization changes
- consent needed

### Delivery
Escalate Level 3 or 5 when:
- release contains destructive migration
- rollback missing
- critical test failing
- security behavior changes
- contract behavior changes

## 4. Human Decision Request Template

```markdown
# Human Decision Request

## Context
What happened?

## Decision Needed
What must be decided?

## Options
1.
2.
3.

## Recommendation
What does the agent recommend?

## Risks
What can go wrong?

## Impacted Artifacts
- PRD
- DDD
- ADR
- Data Model
```

## 5. ADR Proposal Template

```markdown
# ADR Proposal

## Context

## Problem

## Options Considered

## Decision Recommended

## Consequences

## Cost Impact

## Security Impact

## Rollback Plan
```

## 6. Blocker Report Template

```markdown
# Blocker Report

## Severity
Level 5

## Blocker

## Evidence

## Risk

## Required Action

## Owner
```

## 7. Stop Conditions

Agents must stop when:
- required artifact missing
- artifacts contradict each other
- security rule cannot be met
- data loss possible
- tenant isolation unclear
- compliance impact unclear
- architecture change required
- human decision required

## 8. Resume Conditions

Work may resume when:
- decision recorded
- artifact updated
- ADR approved
- blocker removed
- security risk resolved
- acceptance criteria clarified

## 9. Escalation Routing

| Issue | Route To |
|---|---|
| Product ambiguity | Human Product Authority |
| Business rule | Product + Domain Owner |
| Architecture | Architecture Owner |
| Security | Security Owner |
| Compliance | Compliance Owner |
| Infrastructure | Architecture + Finance |
| UX | Product + Design |
| Release blocker | Delivery Owner |

## 10. SLA Recommendations

| Level | Target |
|---|---|
| 1 | no approval |
| 2 | same day |
| 3 | 1 business day |
| 4 | 2 business days |
| 5 | immediate |

## 11. Success Criteria

This matrix is successful when:
- agents stop before harmful decisions
- humans review only meaningful decisions
- ADRs are created before drift
- security blockers are caught early
- delivery remains predictable
