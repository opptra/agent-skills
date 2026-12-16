# Test design decision guide

## Decide before writing the check

State the case in terms a reviewer can verify:

> Given the relevant starting state, when an event occurs, the system must produce an observable result. This test would fail if a specific defect returned. The expected outcome comes from a named requirement, protocol, reviewed example, or incident.

| Decision | Evidence to use |
| --- | --- |
| Add | The suite lacks a check for a distinct contract, failure mode, or integration boundary. |
| Extend | An existing feature test exercises the right boundary and can express another meaningful condition without hiding that condition in shared setup. |
| Move | A cheaper boundary catches the same defect. Keep broader evidence for real wiring, state, or side effects when it adds distinct assurance. |
| Reuse | A current check detects the plausible defect. Additional wording, data, or coverage of the same lines adds value only when it exposes a different rule or failure. |
| Remove | The contract was retired, or a named survivor detects the same defect. For a consequential change, demonstrate that the survivor detects the regression when practical. |

Judge duplication by the contract and failure caught. Tests that run the same code can protect different permissions, time boundaries, or state transitions.

## Choose the boundary and the cases

- **Decision or transformation.** Use the real application logic with controlled inputs. Cover meaningful input classes and test both sides of a consequential boundary. Use named case tables for shared setup and rules. Use separately collected cases when fixture lifecycle, reruns, or worker scheduling matter. Keep assertions together when they describe one scenario.
- **Dependency or infrastructure.** Rely on upstream suites for library algorithms and framework defaults. Test your payloads, configuration, permission scopes, error mapping, and recovery. Run a focused real-dependency contract when compatibility matters. Prefer a cheap hermetic implementation, a confined fake for stateful behavior, or a stub for failure injection. Use interaction assertions when the interaction itself matters, such as a request with narrow scopes or exactly one write.
- **Persistence and concurrency.** Use a real or representative persistence boundary for ordering, rollback, locking, retries, and lease behavior. Use independent connections or actors when the invariant depends on them. Assert durable state and the externally visible effect.
- **User journey.** Choose browser and full workflow tests when the risk depends on several boundaries or real UI state. Keep selectors user-facing and wait on observable state. Use focused API or component cases for variants that a broader journey would repeat. [Playwright guidance on resilient tests](https://playwright.dev/docs/best-practices)
- **Shared rules across adapters.** Exercise the decision matrix at the shared layer. Keep representative success and relevant failure or retry coverage through each supported adapter, consistent with repository parity requirements. Report live or deployed checks separately.

For example, verify that a workbook round-trip preserves your sheet names and escapes formula-like text. When an SDK returns a rate limit, verify your reported status and bounded retry behavior. When a job is delivered twice, verify the persisted receipt and a single external write.

## Review agent-authored expectations

1. Derive the expected result from an approved behavior or independently worked example before using the implementation as evidence. For unclear requirements, record the assumption and resolve choices that affect the contract.
2. Review changed expectations, thresholds, snapshots, skips, and removed cases when an agent also edits implementation. A legitimate contract change should name the requirement that explains it. Keep critical examples compact enough to review directly.
3. For a bug, observe the original failure and the passing fix. For an important new invariant, temporarily introduce a plausible fault in an isolated copy when practical, then verify the intended assertion fails. For example, let a duplicate delivery attempt a second write and check that the test detects it. Restore the implementation before final verification.
4. Treat coverage as a way to find gaps. Trust a check when its assertion and evidence show how it detects a consequential defect. Use targeted mutation or bounded property-based testing where a concrete risk justifies the cost.

## Test software that uses models

- **Software correctness.** Inject controlled model responses, such as valid, malformed, stale, out-of-scope, or unavailable. Run real validation and authorization code and assert the resulting state, dispatch, and allowed or forbidden side effects.
- **Model quality.** Evaluate a pinned model, prompt, and tool contract against versioned scenarios, including realistic examples, edges, and held-out cases when tuning. Prefer deterministic checks for structured outputs and tool effects. Calibrate model or human graders for qualitative judgments and repeat runs when variance affects the decision. Track quality, latency, and cost against a baseline.
- **Operational wiring.** Verify representative real journeys in an authorized environment with scoped data. Record the deployed revision and evidence independently from fixture-backed tests and model evals. Keep deterministic tests in the regular gate and trigger live evals for relevant model, prompt, schema, or routing changes.

A paraphrase belongs in a live eval when it exposes a meaningful model error. A new grammar or authorization decision belongs in a deterministic check. Assert exact text when the text itself is a product or wire contract.

## Organize and select affected tests

1. **Make each feature runnable.** Use the repository’s existing test paths, named suites, or projects to group checks by feature. Add registered markers or tags when a group cuts across files. Use layer, cost, or cadence tags only when they change how a check runs, such as a smoke suite or a live-model eval. Keep related scenarios in readable, named cases and give each case fresh mutable state. Sharding distributes a selected suite across runners.
2. **Run a focused suite first.** During development, run the relevant test file, group, or project through the repository’s native runner. For example, a Python project may run `python -m pytest tests/test_reports.py`, while a tagged browser suite may use `npx playwright test --grep @reports`. Use a marker or tag when the repository actually defines it.
3. **Map changes to suites and their consumers.** For CI selection, diff against the PR base and use the repository’s dependency graph or a maintained path-to-suite map. Include dependents and their boundary checks, including cross-module and platform paths. Cover added, deleted, and renamed files. Map shared fixtures, schemas, migrations, lockfiles, and runner configuration to every suite they can affect. Run broader checks when the map, diff, or dependency impact is uncertain.
4. **Validate the selector before relying on it.** Check expected selections for representative feature, shared, and unknown-path changes. Run the proposed selection alongside the full suite on the same revisions. Investigate any relevant failure that only the full suite catches. Track runtime and missed failures, and keep the full required checks on the revision eligible to merge. A detection heuristic such as Playwright’s `--only-changed` fits an early feedback run.

| Change | Focused verification |
| --- | --- |
| Report formatting within one feature | Report formatting cases and the export contract that consumes their output. |
| A shared authorization rule | The rule’s unit suite and the API, worker, and provider contracts that enforce it. |
| A global test fixture, a runner configuration change, or an unmapped path | Broader verification covering all possible consumers. Use the full applicable suite when the impact is unknown. |

[Repository-native focused runs](https://github.com/addyosmani/agent-skills/blob/main/skills/test-driven-development/SKILL.md#discover-the-stack-first) · [Feature and layer tags in Playwright](https://github.com/currents-dev/playwright-best-practices-skill/blob/main/playwright-best-practices/core/test-tags.md) · [Playwright change-based feedback](https://playwright.dev/docs/ci#fail-fast)

## Reduce runtime without losing evidence

1. Profile slow suites and distinguish setup, test execution, teardown, and CI infrastructure time. Reuse immutable templates or caches, and keep separate mutable state. Prefer explicit synchronization or controlled clocks to real sleeps except where real process or timing behavior is the subject.
2. Group genuinely equivalent checks and replace repeated expensive journeys with boundary checks that catch the same failure. Keep a smaller set of representative cross-boundary journeys.
3. Run affected checks while developing and keep the full required gate for merge. Validate impact rules against the full suite. Compare elapsed time, runner usage, and flaky failures before increasing concurrency or adding shards.

## Further reading

- Public boundaries, independent expected results, and realistic doubles. [Matt Pocock’s TDD skill](https://skills.sh/mattpocock/skills/tdd)
- Failure-first evidence and tests of owned behavior. [Superpowers TDD](https://skills.sh/obra/superpowers/test-driven-development) · [Writing Good Tests](https://github.com/obra/superpowers/blob/main/skills/test-driven-development/writing-good-tests.md)
- Repository-native commands, boundary fidelity, and fixture design. [Addy Osmani’s TDD skill](https://skills.sh/addyosmani/agent-skills/test-driven-development) · [Python Testing Patterns](https://skills.sh/wshobson/agents/python-testing-patterns)
- Browser readiness, isolation, and fixture guidance. [Currents Playwright skill](https://skills.sh/currents-dev/playwright-best-practices-skill/playwright-best-practices)
- Reviewable behavioral examples and live-agent evaluation. [Tests as data](https://martinfowler.com/articles/tests-as-data.html) · [Anthropic’s agent eval guidance](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) · [OpenAI’s eval best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
