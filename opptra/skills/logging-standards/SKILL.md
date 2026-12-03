---
name: logging-standards
description: Adds and verifies structured application logging for Opptra APIs, jobs, and workers. Use when asked to add logs, define logging fields or levels, correlate requests and jobs, or prove runtime behavior from logs.
---

# Logging standards

## Skill version check

Follow [Skill freshness](../session/SKILL.md#skill-freshness) once per request unless the factory pins the provisioned skills revision.

## Design and implement

1. Name the operator question the log must answer. Inspect the existing logger, middleware or job wrapper, platform logs, and destination. Reuse the established logging path. Use JSON on stdout for Opptra runtimes that collect it. Avoid duplicating platform access events that already answer the question.
2. Give one boundary ownership of each logical operation's completion event. Preserve outcomes for success, expected rejection, timeout, retry exhaustion, and unexpected failure wherever applicable. Lower layers can attach context or report a distinct state change such as a retry. Report an exception once at the boundary that owns it. Preserve response status, error propagation, and job exit codes. A successful empty import and a failed fetch must produce distinguishable outcomes.
3. Keep `timestamp`, `severity`, `message`, `service`, and `environment` in the standard envelope. Use a stable `event` name and typed fields for `outcome`, `duration_ms`, and the relevant request or run ID. Use a stable `error_code` on failure. Carry the logical operation ID across async work and record an attempt number or ID for retries. Use active trace and span context where available. Follow the collector's field mappings so the destination can actually link the trace.
4. Use INFO for ordinary completion, WARN for recoverable anomalies that merit attention, and ERROR for unexpected terminal failures. Follow the repository's conventions for expected rejections. Use DEBUG for targeted diagnosis. Tag temporary probes with a unique searchable marker and remove them when finished.
5. Allowlist fields. Exclude tokens, credentials, raw payloads, and sensitive personal data from messages, structured fields, and exceptions. Check nested metadata as well as strings. Keep operational logging failures from changing the application's result or masking its original error. Follow applicable delivery policy for audit events.
6. Identify which records must remain visible under supported log levels. Where volume warrants sampling, make the decision once the outcome is known and preserve visibility of failures and slow operations. Document what is sampled so operators can interpret counts.

## Verify the emitted records

Run the normal entry point for success and representative failure. Check actual serialized records for parseable JSON, expected fields and outcomes, the correct ID, and one completion event per operation. Run two operations concurrently to detect context leaks. Where retries apply, verify the operation ID stays consistent and attempts are distinguishable. Use a fake secret to exercise error output and simulate a serialization or delivery failure to verify the original outcome survives.

Query the configured destination by ID and verify trace linkage when supported. Report the command or query and sanitized evidence. State which checks reached the destination and which used local output. Use the [worked examples](reference.md) for HTTP and scheduled jobs.
