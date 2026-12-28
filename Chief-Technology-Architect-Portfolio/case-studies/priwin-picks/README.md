# Priwin Picks — Architecture Case Study

**Status:** Planned  
**System type:** Android application for bet predictions and bankroll management  
**Platform:** Android / Jetpack Compose  
**Repository:** https://github.com/BenBrymo/Priwin

## Purpose of this case study

Document the architecture of the existing Priwin Picks application, understand its boundaries and dependencies, and identify justified opportunities to improve maintainability, reliability, security and user experience.

This case study is an architecture investigation. It does not imply that every proposed improvement has been implemented.

## Scope

Investigate the relevant parts of the application, including:
- Lite and Pro product boundaries and shared code.
- Navigation and screen composition.
- Prediction and slip workflows.
- Bet tracking and settlement.
- Bankroll and stake-budget calculations.
- Data persistence, caching and refresh behaviour.
- External services and integrations, if present.
- Authentication, access control and data protection, if present.
- Testing and release/deployment practices.

Only describe details verified from the actual codebase or reliable project documentation.

## Case-study contents

| Area | File or folder | Status |
|---|---|---|
| Context and scope | `assessment/context-and-scope.md` | Planned |
| Initial observations | `assessment/initial-observations.md` | Planned |
| Requirements and quality attributes | `assessment/requirements-and-quality-attributes.md` | Planned |
| Existing module map | `architecture/module-map.md` | Planned |
| C4 diagrams | `diagrams/` | Planned |
| Patterns and trade-offs | `assessment/patterns-and-tradeoffs.md` | Planned |
| Risks and recommendations | `assessment/recommendations.md` | Planned |
| Architecture decisions | `decisions/` | Planned |
| Validation evidence | `evidence/` | Planned |

## Rules for accurate documentation

- Separate **current state** from **target state**.
- Mark unverified assumptions explicitly.
- Do not publish private keys, credentials, tokens, personal information or production data.
- Do not include proprietary code unless it is yours to publish and safe to disclose.
- A recommendation is not an implemented feature.
- A passing test is evidence only for the behaviour that test actually covers.

## Final outcome

A clear architecture report that explains how Priwin Picks is structured, why its current design works as it does, where its important risks or constraints are, and which improvements should be prioritised.
