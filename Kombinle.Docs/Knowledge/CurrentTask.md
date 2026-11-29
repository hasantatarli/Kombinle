# Current task — Phase 2 rich garment semantics

## Goal
Validate category diversity and style suitability with expanded wardrobes before expanding engine scope.

## Status
Proposed next engineering task; documentation baseline is current work. Existing style traits and occasion preferences implemented per prior docs. Normal generation category-first grouping observed; TopBottom parity missing in reviewed code.

## In scope
Reproduce parity gap, inspect candidate budgets, compare Business Meeting / Smart Casual, verify summer/winter guardrails, run tests.

## Out of scope
Dynamic caps or BestPool changes without agreement; user preference learning, feedback-driven ranking, rotation memory, shopping, AI garment classification.

## Success criteria
Evidence-backed regression tests, deterministic bounded generation, no context regressions; agree fix before implementation.

## References
ChatGPTReview, Testing, CombinationGenerator, BestPoolBuilder, category catalog.

## Previous task snapshot
PHASE 2 - Rich Garment Semantics

Goal:
Separate style suitability from thermal suitability.

Planned:
- Style trait system
- Occasion style preference
- Material semantics
- Visual semantics
- Fit / silhouette semantics
- 

PHASE 2.1 - Style Trait System

Design semantic style traits independent from:
- Formality
- Thermal suitability
- Layer semantics

Initial trait candidates:
- BusinessAppropriate
- SmartCasualAppropriate
- CasualAppropriate


In Progress
PHASE 2.1 - Style Suitability

Completed:
- StyleTraits
- Occasion style preferences
- Style suitability scoring v1
- Style suitability regression tests

Next:
- Observe scoring behavior
- Expand style semantics if needed

## NOT DOING NOW
- User preference learning
- Feedback-driven ranking
- Rotation memory
- Shopping recommendations
- AI garment classification

