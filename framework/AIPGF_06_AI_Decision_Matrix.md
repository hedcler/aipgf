# AIPGF AI Decision Matrix v1.0

Status: Approved  
Framework: AI Product Genesis Framework  
Category: AI Governance

## 1. Purpose

Define who owns each decision type: AI, Human, Shared, or ADR-required.

## 2. Ownership Types

- AI: agent may decide autonomously.
- Shared: AI may propose, human or review process approves.
- Human: explicit human decision required.
- ADR: formal Architecture Decision Record required.
- Forbidden: not allowed.

## 3. Severity Levels

- Low: local and reversible.
- Medium: affects one module or non-critical UX.
- High: affects domain, data, API, security, cost or multiple modules.
- Critical: affects strategy, compliance, tenant isolation, infrastructure or sensitive data.

## 4. Product Decisions

| Decision | Owner | Severity | Artifact |
|---|---|---:|---|
| Change target market | Human | Critical | Product Positioning |
| Change target persona | Human | High | Personas |
| Add new persona | Shared | Medium | Personas |
| Change value proposition | Human | Critical | Product Vision |
| Add MVP feature | Human | High | PRD |
| Remove MVP feature | Human | High | PRD |
| Split feature into stories | AI | Low | Backlog |
| Improve acceptance criteria | AI | Low | Backlog |
| Change North Star Metric | Human | Critical | Success Metrics |
| Change roadmap order | Shared | Medium | Roadmap |

## 5. Domain Decisions

| Decision | Owner | Severity | Artifact |
|---|---|---:|---|
| Create central entity | Shared | High | DDD |
| Create bounded context | Human + ADR | Critical | Context Map |
| Create value object | AI | Low | DDD if reused |
| Change aggregate boundary | Shared + ADR | High | Aggregate Map |
| Add business rule | Shared | High | Business Rules |
| Remove business rule | Human | High | Business Rules |
| Change financial rule | Human | Critical | Business Rules |
| Add domain event | Shared | Medium | Event Model |
| Change event payload | Shared | High | Event Model |
| Remove event | Human | High | Event Model |

## 6. Data Decisions

| Decision | Owner | Severity | Artifact |
|---|---|---:|---|
| Add non-critical nullable column | AI | Medium | Data Model |
| Add required column | Shared | High | Data Model |
| Create table | Shared + ADR | High | Data Model |
| Remove table | Human + ADR | Critical | Data Model |
| Change column type | Shared | High | Migration Plan |
| Create index | AI | Medium | Data Model |
| Change multi-tenancy strategy | Human + ADR | Critical | ADR |
| Change retention policy | Human | Critical | Compliance |
| Hard delete sensitive entity | Human | Critical | Data Lifecycle |
| Create reversible migration | AI | Medium | Migration Strategy |

## 7. API Decisions

| Decision | Owner | Severity | Artifact |
|---|---|---:|---|
| Implement documented endpoint | AI | Low | OpenAPI |
| Add new endpoint | Shared | Medium | OpenAPI |
| Change endpoint path | Shared | High | OpenAPI |
| Change request schema | Shared | High | OpenAPI |
| Change response schema | Shared | High | OpenAPI |
| Add error code | Shared | Medium | Error Catalog |
| Remove endpoint | Human | High | OpenAPI |
| Introduce GraphQL | Human + ADR | Critical | ADR |
| Expose sensitive field | Forbidden | Critical | Security |

## 8. Frontend Decisions

| Decision | Owner | Severity | Artifact |
|---|---|---:|---|
| Implement documented screen | AI | Low | Screen Catalog |
| Create private component | AI | Low | Component Catalog optional |
| Create reusable component | Shared | Medium | Component Catalog |
| Change primary navigation | Human | High | Screen Catalog |
| Change critical flow | Human | High | User Journey |
| Change design tokens | Shared | High | Design System |
| Ignore accessibility | Forbidden | High | Design System |
| Add field to form | Shared | Medium | PRD / Screen Catalog |
| Remove required field | Human | High | PRD |

## 9. Architecture Decisions

| Decision | Owner | Severity | Artifact |
|---|---|---:|---|
| Refactor local function | AI | Low | None |
| Refactor module without contract change | AI | Medium | Technical Note |
| Change architecture pattern | Human + ADR | Critical | ADR |
| Add microservice | Human + ADR | Critical | ADR |
| Add queue | Human + ADR | High | ADR |
| Add distributed cache | Human + ADR | High | ADR |
| Change backend framework | Human + ADR | Critical | ADR |
| Change frontend framework | Human + ADR | Critical | ADR |
| Add small utility dependency | AI | Low | Dependency note |
| Add major dependency | Shared | Medium | Technical Proposal |

## 10. Infrastructure Decisions

| Decision | Owner | Severity | Artifact |
|---|---|---:|---|
| Change env var value | AI | Low | Deployment docs |
| Add env var | Shared | Medium | Deployment docs |
| Add AWS service | Human + ADR | Critical | ADR |
| Change cloud region | Human + ADR | Critical | ADR |
| Change instance type | Human + ADR | High | ADR |
| Add staging environment | Human + ADR | High | ADR |
| Add CDN/WAF | Human + ADR | High | ADR |
| Add managed database | Human + ADR | High | ADR |
| Change DNS strategy | Human + ADR | Critical | ADR |
| Change backup strategy | Human + ADR | Critical | Recovery Plan |

## 11. Security Decisions

| Decision | Owner | Severity | Artifact |
|---|---|---:|---|
| Add input validation | AI | Low | Security Guidelines |
| Add rate limiting | AI | Medium | Security Guidelines |
| Change auth method | Human + ADR | Critical | Security |
| Change authorization model | Human + ADR | Critical | Security |
| Remove tenant check | Forbidden | Critical | Security |
| Log sensitive data | Forbidden | Critical | Security |
| Add admin bypass | Forbidden | Critical | Security |
| Change CORS policy | Shared | High | Security |
| Change CSP | Shared | High | Security |
| Change password hashing | Human + ADR | Critical | Security |

## 12. Testing Decisions

| Decision | Owner | Severity | Artifact |
|---|---|---:|---|
| Add unit test | AI | Low | Testing Strategy |
| Add integration test | AI | Low | Testing Strategy |
| Add E2E test | AI | Medium | Testing Strategy |
| Remove flaky test | Shared | Medium | Testing Strategy |
| Reduce coverage target | Human | High | DoD |
| Skip critical test | Forbidden | Critical | DoD |
| Change testing strategy | Shared | High | Testing Strategy |

## 13. Delivery Decisions

| Decision | Owner | Severity | Artifact |
|---|---|---:|---|
| Create feature branch | AI | Low | Delivery Strategy |
| Create PR | AI | Low | Delivery Strategy |
| Merge without checklist | Forbidden | High | Review Checklist |
| Change release plan | Human | High | Release Strategy |
| Create rollback plan | AI | Medium | Release Strategy |
| Run production migration | Shared | Critical | Migration Strategy |
| Hotfix production | Shared | High | Release Strategy |
| Skip security review | Forbidden | Critical | Security |

## 14. Default Rule

If a decision is not listed:
- AI may decide if local, reversible and low-risk.
- Escalate if it affects contract, domain, data, architecture or security.
- Human decides if it affects strategy, compliance or recurring cost.
- ADR is required if it introduces infrastructure or architecture change.

## 15. Decision Record Template

```yaml
decision:
  id: DEC-000
  title:
  owner:
  severity:
  context:
  options:
  decision:
  consequences:
  artifacts_updated:
```
