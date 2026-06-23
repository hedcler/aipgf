# AIPGF AI Review Checklist v1.0

Status: Approved  
Framework: AI Product Genesis Framework  
Category: AI Governance

## 1. Purpose

Create objective review gates for AI-generated work before merge, release or architecture change.

## 2. Review Types

- Task Review
- Pull Request Review
- Release Review
- Architecture Review
- Security Review
- AI Governance Review

## 3. Universal Review Checklist

### Requirement Alignment
- [ ] Related requirement/story is identified.
- [ ] Scope is respected.
- [ ] Out-of-scope items were not implemented.
- [ ] Acceptance criteria are satisfied.
- [ ] No undocumented feature was added.

### Artifact Alignment
- [ ] PRD consulted.
- [ ] Business Rules consulted when applicable.
- [ ] DDD consulted when applicable.
- [ ] ADRs consulted when applicable.
- [ ] Data Model consulted when applicable.
- [ ] Event Model consulted when applicable.
- [ ] OpenAPI consulted when applicable.
- [ ] Design System consulted when applicable.
- [ ] Security Guidelines consulted when applicable.
- [ ] AI Decision Matrix consulted when applicable.

### Implementation Quality
- [ ] Change is small and focused.
- [ ] Code is readable.
- [ ] No unnecessary abstraction.
- [ ] No unnecessary dependency.
- [ ] Errors are handled.
- [ ] Logs are useful and safe.
- [ ] Performance impact considered.

### Testing
- [ ] Unit tests updated or added.
- [ ] Integration tests updated or added when needed.
- [ ] E2E tests updated or added for critical flows.
- [ ] Error cases tested.
- [ ] Authorization cases tested when applicable.
- [ ] Existing tests pass.

### Security
- [ ] Authentication validated.
- [ ] Authorization validated.
- [ ] Tenant isolation validated.
- [ ] Input validation implemented.
- [ ] Output sanitization implemented.
- [ ] Sensitive data not logged.
- [ ] IDOR risk checked.
- [ ] Rate limiting considered for public routes.
- [ ] Upload validation implemented when applicable.
- [ ] Audit log implemented when required.

### Data
- [ ] Migration reviewed.
- [ ] Rollback considered.
- [ ] Indexes considered.
- [ ] Constraints considered.
- [ ] Existing data preserved.
- [ ] Soft delete/TTL respected.
- [ ] Auditability preserved.

### API
- [ ] OpenAPI updated.
- [ ] Response shape follows standard.
- [ ] Error code follows catalog.
- [ ] Pagination applied in list endpoints.
- [ ] Filters validated.
- [ ] Versioning respected.

### UX
- [ ] Screen follows Screen Catalog.
- [ ] Components follow Design System.
- [ ] Empty state handled.
- [ ] Loading state handled.
- [ ] Error state handled.
- [ ] Responsive behavior checked.
- [ ] Accessibility baseline checked.

### Observability
- [ ] Logs structured.
- [ ] Analytics event emitted when applicable.
- [ ] Audit event emitted when applicable.
- [ ] Critical failures observable.

### Documentation
- [ ] Relevant docs updated.
- [ ] Decision recorded when needed.
- [ ] ADR created when needed.
- [ ] README updated when needed.

## 4. Pull Request Template

```markdown
# Summary

# Requirement IDs

# Artifacts Consulted

# Changes

# Tests

# Security Notes

# Risks

# Rollback Plan
```

## 5. Release Review Checklist

### Scope
- [ ] Release scope defined.
- [ ] Out-of-scope items excluded.
- [ ] Product owner approved value delivered.

### Quality
- [ ] Automated tests passed.
- [ ] Critical journeys validated.
- [ ] Migration reviewed.
- [ ] Rollback plan exists.
- [ ] Monitoring/logging active.

### Security
- [ ] No known critical vulnerability.
- [ ] Secrets not exposed.
- [ ] Permissions reviewed.
- [ ] Private routes protected.
- [ ] Sensitive data protected.

### Operations
- [ ] Recent backup exists.
- [ ] Deploy plan defined.
- [ ] Rollback plan defined.
- [ ] Release owner defined.
- [ ] Production impact understood.

## 6. Architecture Review Checklist

Required when changing:
- infrastructure
- database strategy
- modules
- integration patterns
- cache
- queue
- deployment
- security architecture

Checklist:
- [ ] Real problem proven.
- [ ] Alternatives considered.
- [ ] Cost estimated.
- [ ] Operational impact estimated.
- [ ] Security impact evaluated.
- [ ] AI-agent impact evaluated.
- [ ] ADR created or updated.
- [ ] Migration plan exists.
- [ ] Rollback plan exists.

## 7. Security Review Checklist

Required for:
- new private endpoint
- upload
- authentication
- authorization
- personal data
- financial data
- contracts
- integrations
- logs
- infrastructure

Checklist:
- [ ] Threat model consulted.
- [ ] Authentication enforced.
- [ ] Authorization enforced on backend.
- [ ] Tenant isolation enforced.
- [ ] Sensitive data protected.
- [ ] Logs sanitized.
- [ ] Input validation implemented.
- [ ] Output sanitization implemented.
- [ ] Rate limit considered.
- [ ] Audit implemented.
- [ ] Security tests created.

## 8. AI Governance Review

- [ ] Agent did not take restricted decision.
- [ ] Agent did not violate ADR.
- [ ] Agent did not create infrastructure.
- [ ] Agent did not create undocumented business rule.
- [ ] Agent did not alter domain model silently.
- [ ] Agent did not alter public contract silently.
- [ ] Agent escalated ambiguity.
- [ ] Agent respected Decision Matrix.
- [ ] Agent respected Escalation Matrix.

## 9. Review Outcomes

- Approved
- Approved with notes
- Changes requested
- Escalation required
- Rejected

## 10. Non-Negotiable Blockers

Block merge/release if:
- tenant isolation missing
- private endpoint without authentication
- authorization only on frontend
- sensitive data in logs
- destructive migration without plan
- OpenAPI broken
- ADR violated
- PRD violated
- critical tests missing
- out-of-scope feature added
- human decision taken by AI
