# Testing & regression

Existing suites: Kombinle.Api.Tests/DecisionResponseSmokeTests.cs and Kombinle.Core.Tests (context, alternatives, fallback, catalogs, feedback). Run from repository root: `dotnet test Kombinle.sln`. Earlier conversations reported 54 API tests passing after migration fixes; not a current verified count.

Proposed scenarios: category diversity parity across normal and TopBottom; same-category colors; Polo catalog-only addition; Coat Heavy provider lookup; Summer Indoor no warm top; Summer Casual no unnecessary structured anchor; Winter Outdoor protective layer; no duplicate protection; Dress/TopBottom isolation; deterministic rotation and meaningful alternatives; BestPool threshold for negative scores; extended male and female wardrobes; Business Meeting vs Smart Casual. Capture input, candidate pool, ranking, best, alternatives, context codes and expected invariant. Avoid brittle exact scores unless contract requires them.

Baseline review did not execute tests. Record actual command, commit, counts and failures before claiming validation.
