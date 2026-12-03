---
name: testing-standards
description: Designs and reviews test coverage, test layers, isolation, and affected-test selection. Use when setting up a test suite, deciding which tests to add, reviewing generated tests, or improving test suite structure and runtime.
---

# Testing standards

## Skill version check

Follow [Skill freshness](../session/SKILL.md#skill-freshness) once per request unless the factory pins the provisioned skills revision.

1. Inspect repository rules, test commands, fixtures, existing coverage, and CI gates. Start with the requirement, invariant, or observed regression. Identify the nearest existing test and the incorrect behavior that the new or revised check should catch. Use the [test skill](../test/SKILL.md) to verify acceptance criteria for a concrete change.
2. Group by feature or module and classify by dependencies. Cover business-rule combinations with fast unit tests, use disposable database tests for SQL and transaction behavior, use connector contracts for payloads and error mapping, and exercise route wiring at the API boundary. Reserve end-to-end tests for representative user journeys. Run live external checks explicitly with isolated resources.
3. Assert independently derived observable results. Prefer targeted boundary cases and parameterize combinations that affect behavior. Exercise known regressions at a seam that can reproduce the original failure and prove the test detects it. Use bounded property-based checks where invariants benefit from varied inputs. Keep explicit examples for known regressions.
4. Use small fixtures, deterministic clocks and seeds where needed, and minimal external dependencies. Use transaction rollback only when the paths under test share the necessary transaction. Exercise locking and committed-data behavior with independent connections. Give parallel workers isolated databases, files, and mutable resources. Benchmark with a small worker count before increasing it.
5. Run focused affected tests during development. Include configuration, SQL, migrations, shared code, fixtures, and scripts in the impact model. Fall back to broader checks on shared or unmapped changes and preserve the full required check before merge. If introducing selection, compare the proposed selection with full-suite results before relying on it.
6. For performance work, measure setup, execution, teardown, flakiness, and runner usage on comparable runs. Reduce expensive duplicated setup before adding workers. Keep deployment, security, and other required gates in place.

Report the behaviors covered, the test layers used, the commands and results, and any required checks still unverified. For test-suite changes, include before and after measurements when available. See [SDLC issue #22](https://github.com/opptra/sdlc-resources/issues/22) for the testing standard's source.
