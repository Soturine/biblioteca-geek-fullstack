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

## Worked transactional scenario (NOT_RUN)

Map actual routes, roles, reservation/loan services, MySQL schema and MongoDB log semantics before implementation; the following is a candidate, conditional on confirmed rules. In disposable DB create two fictional authorized readers and one available copy. Concurrent requests should not both claim the last copy when exclusivity is required. Read authoritative database state and actual HTTP responses; a PDF/report must agree with stored events, not just exist. Add permitted reader action, unauthorized cross-user access, repeated request and audit-log outage; verify that the documented policy determines outcomes, not a particular locking mechanism. Compare keeping existing MVC/service design, targeted transaction/constraint and a larger redesign only if needed. Native tests and real DB integration protect invariants; user walkthrough validates actual reservation experience. Record revision, fixture, concurrent execution schedule and resulting rows; no production database or new dependencies. [NASA V&V](https://www.nasa.gov/reference/5-0-product-realization/).
