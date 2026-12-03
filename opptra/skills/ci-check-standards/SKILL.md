---
name: ci-check-standards
description: Designs and reviews CI checks for useful feedback, merge safety, security, reliability, and cost. Use when creating or changing GitHub Actions workflows, PR checks, merge gates, runner choices, caching, or CI triggers.
---

# CI check standards

## Skill version check

Follow [Skill freshness](../session/SKILL.md#skill-freshness) once per request unless the factory pins the provisioned skills revision.

1. **Identify ownership and merge rules.** Inspect workflow callers, reusable workflows, deployment boundaries, and required checks or rulesets. Find the owning source before editing a generated workflow. For each check, name the failure it detects, its trigger, and where that failure must block delivery. Reuse the team's workflow and repository commands where applicable.
2. **Put checks at the right stage.** Keep common PR updates fast with relevant lint, type checks, and targeted tests. Run the required integration, build, and platform checks at a stage that evaluates the revision eligible to merge, including merge queues when configured. Schedule or explicitly trigger expensive auxiliary work where it does not form part of merge safety. Preserve required check names and failure propagation. If irrelevant changes can skip work, ensure the required check still reports a valid status for every eligible PR. Use a conservative fallback for shared or unknown changes.
3. **Isolate runs and limit privileges.** Use minimum token permissions and the repository's dependency pinning rules. Keep untrusted PR code away from write credentials, deployment environments, and privileged runners. Use approved credential mechanisms for jobs that need access. Give tests independent resources, set appropriate timeouts, and make failures actionable with clear steps and sanitized artifacts.
4. **Control work before changing runners.** Cancel superseded read-only PR checks using a workflow- and PR-specific concurrency group. Preserve serialization and completion semantics for releases and jobs with side effects. Filter irrelevant work, avoid duplicate triggers, and cache reproducible dependencies with platform and lockfile keys. Evaluate parallelism and runner changes with both feedback time and cost per successful run. Track minutes and failures by workflow.
5. **Verify representative paths.** Use repository workflow validation and test changed commands locally where possible. Check the event and status behavior for code-only, docs-only, draft-to-ready, superseded, and failing PRs where applicable. If a merge queue exists, verify its event and check result. Confirm that a deliberate failure reaches the required status. Distinguish workflow behavior observed on GitHub from static checks. If editing a reusable workflow, check representative callers and its input and permission contracts.

Report the trigger-to-check mapping, required statuses, evidence, and remaining gaps. Use [SDLC issue #12](https://github.com/opptra/sdlc-resources/issues/12) for the cost optimization context and [testing standards](../testing-standards/SKILL.md) for test selection.
