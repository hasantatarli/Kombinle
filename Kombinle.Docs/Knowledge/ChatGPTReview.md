# 15 — ChatGPT Review

Date: 2026-11-29. Static, partial review of baseline ded7621e2eb38a07add9d9f25b62b82bed6a7a1e. No build/test execution. Findings are not blanket code-quality certification.

## Findings
| ID | Priority proposed | Evidence | Action |
|---|---|---|---|
| R01 | P1 | CombinationGenerator.Generate groups alternatives by EffectiveCategoryId; GenerateTopBottomMode only orders different categories first | Add parity regression; consider shared selector after approval |
| R02 | P1 | Generator MaxVariantsPerAnchor=4, MaxAltsPerSlot=2; fixed slot iteration can consume budget before later slots | Measure coverage with extended wardrobes; retain bounded search |
| R03 | P1 | BestPoolBuilder MaxPoolSize=5, threshold .75, no hard fails/warnings and ContextDelta >= best | Verify actual pool vs prior conversation count; test negative/zero scores and rotation; no cap change yet |
| R04 | P1 | CategorySemantics static mutable Provider; empty commented legacy map; JSON provider maps Group/Traits/Slots | Investigate test isolation and fallback parity; Family/SubType metadata not consumed by this provider |
| R05 | P2 | Generator comments still describe 2 variants/1 alternative; commented debug and return paths | Cleanup separately after regression coverage |
| R06 | P2 | AlternativePicker contains Shirt-specific reason codes and reason-text prefix matching | Evaluate catalog/code boundary and localization without changing behavior |
| R07 | P1 | Generate multi-mode path uses maxResults*3 per mode and returns deduped union without final Take; normal path truncates before scoring | Characterize candidate budgets and ordering bias before redesign |

## Product risks
Business vs Smart Casual differentiation (Chino/DressPants/Polo), category-first selection losing same-category color choices, broad female wardrobe coverage, onboarding friction and modest persona completeness. These are investigation topics, not established defects.

## Recommended order
Reproduce R01 with tests; inspect candidate coverage and score distributions; then decide dynamic variant cap or BestPool sizing. Do not introduce business rules to mask migration lookup bugs. No code changes or test-pass claims in this review.
