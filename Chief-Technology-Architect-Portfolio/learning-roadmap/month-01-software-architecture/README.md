# Month 1 — Software Architecture Foundations

**Status:** Planned  
**Primary case study:** Priwin Picks  
**Primary reading:** *Fundamentals of Software Architecture: An Engineering Approach* — Mark Richards and Neal Ford.

## Objective

Develop the ability to describe an existing software system, evaluate its structure and quality attributes, explain architectural trade-offs, and propose improvements supported by evidence.

## Weekly plan

### Week 1 — Architectural thinking and SOLID
- Read the book's introductory architecture material and relevant SOLID discussions.
- Learn functional requirements versus quality attributes.
- Identify the system's major responsibilities and constraints.
- Review SOLID principles against real examples; do not force every principle into every class.

**Deliverable:** `case-studies/priwin-picks/assessment/initial-observations.md`

### Week 2 — Modularity, cohesion, coupling and clean architecture
- Identify modules, packages and their responsibilities.
- Examine dependency direction and boundaries.
- Look for duplicated responsibilities, cycles and inappropriate coupling.
- Distinguish existing architecture from proposed improvements.

**Deliverable:** `case-studies/priwin-picks/architecture/module-map.md`

### Week 3 — Architectural styles and design patterns
- Review layered, modular monolith, client-server and other relevant styles.
- Identify patterns actually present in the application.
- Record where a pattern is useful and where it would add unnecessary complexity.
- Avoid recommending microservices without a demonstrated need.

**Deliverable:** `case-studies/priwin-picks/assessment/patterns-and-tradeoffs.md`

### Week 4 — C4 diagrams and architecture decisions
- Create a C4 System Context diagram.
- Create a Container diagram.
- Create Component diagrams for important areas.
- Write at least three ADRs based on real architectural decisions or clearly labelled proposed decisions.

**Deliverable:** diagrams, ADRs and a final architecture assessment.

## Month-end acceptance checklist

- [ ] Scope, purpose and system boundaries are documented.
- [ ] Existing architecture is distinguished from proposed architecture.
- [ ] Key quality attributes and constraints are documented.
- [ ] C4 Context diagram is complete.
- [ ] C4 Container diagram is complete.
- [ ] At least one relevant Component diagram is complete.
- [ ] Module responsibilities and dependencies are documented.
- [ ] SOLID, cohesion and coupling observations use concrete examples.
- [ ] At least three ADRs are written or explicitly marked as proposed.
- [ ] Risks, trade-offs and next steps are recorded.
- [ ] No confidential information, secrets or personal data are published.

## Important

The purpose is not to redesign Priwin Picks in one month. First understand and accurately document the current system. Recommendations must be justified, and implementation claims must be verifiable.
