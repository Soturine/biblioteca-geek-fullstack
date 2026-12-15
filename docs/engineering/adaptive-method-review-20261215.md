# Adaptive engineering and evaluation review — biblioteca-geek-fullstack

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata; not a full source, runtime or security audit. No change to existing release/requirements.

## Observed baseline
README.md: academic Node/Express/MySQL/MongoDB, JWT roles, catalog/reservation/loan flows, reports.

## Method selection and rationale
DDD-light and BDD/ATDD for role and loan obligations, contract/database integration and selective TDD for concurrency and permission boundaries. Characterize existing MVC/service behavior before changes. Use real UI walkthroughs for readers and admins.

## Candidate qualification scenarios
Two readers reserve last available copy concurrently; no double allocation. Reader must not edit another reader's reservation by direct API access; legitimate admin flow still works. Verify report contents against source state, not existence of PDF or green UI alone; ensure MongoDB log failures do not silently falsify audit status.

## Boundaries and next evidence
Use disposable DB and fictional users, no new architecture mandate; maintain academic scope and license. Check native runner and actual migration before any runtime claim.

## Adaptive lifecycle decision
Before material discovery, development, audit, correction or promotion inspect actual code, requirements, tests, prior decisions and risk. Compare current approach, alternative approaches (including novel ones), hybrid and simplification/no change. Research up-to-date primary sources when it can change a material decision; record date/version, evidence, fit, cost and limitations; if unavailable or unauthorized say so. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit whether tests protect a capability or essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test negative and benign controls, distinguish real execution from mock, and qualify the grader. Reassess when evidence changes. Use the smallest sufficient process; no new dependencies, universal gate or metric-count target. All proposed examples NOT_RUN.

## Research leads (recheck at adoption)
- https://csrc.nist.gov/Projects/ssdf
- https://standards.ieee.org/ieee/29119-4/7500/
- https://www.w3.org/WAI/test-evaluate/
