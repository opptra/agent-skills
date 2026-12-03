# Logging verification examples

Use a local or isolated test environment. Adapt the commands to the repository's normal entry points and the test fixtures it provides.

## HTTP request

Start the service with JSON logging enabled. Exercise one known route twice concurrently with distinct test inputs. Exercise an isolated failure fixture as well. Obtain the request IDs from the response headers where supported, or inspect the captured completion records. Check that each ID matches its own operation and that retry or dependency records carry the matching context.

Set `LOG_TEST_URL_A` and `LOG_TEST_URL_B` to two test URLs whose inputs you can distinguish in the fixture. Capture each response independently:

```bash
curl -sS -D a.headers -o a.body "${LOG_TEST_URL_A:?set the first test URL}" &
pid_a=$!
curl -sS -D b.headers -o b.body "${LOG_TEST_URL_B:?set the second test URL}" &
pid_b=$!
wait "$pid_a"
wait "$pid_b"
```

Check both statuses and match each response ID to its completion record. Repeat with the failure fixture.

An example completion record before ingestion:

```json
{"timestamp":"2026-12-03T09:00:00Z","severity":"INFO","message":"Request completed","service":"catalog-api","environment":"staging","event":"http.request.completed","outcome":"success","duration_ms":42,"request_id":"test-request-a","http_status":200}
```

In Cloud Logging, query `jsonPayload.event="http.request.completed" AND jsonPayload.request_id="test-request-a"`. Where tracing is enabled, verify the entry's mapped trace and span fields and open the linked trace. Use the [Cloud Logging field mappings](https://docs.cloud.google.com/logging/docs/structured-logging) for the configured ingestion method.

## Scheduled import

Run the job's normal command with an empty successful response, then run it with a stubbed terminal upstream failure. Capture stdout and the exit status for each invocation:

```bash
status=0
run_import_job > run.jsonl || status=$?
printf 'exit=%s\n' "$status"
jq -c 'select(.event == "catalog.import.completed")' run.jsonl
```

Define `run_import_job` as a shell function that invokes the normal job command with the chosen fixture before running. Use separate captures for the two runs. The empty fixture should exit zero and report `outcome="success"` and `records_processed=0`. The terminal failure should exit non-zero and produce a record like:

```json
{"timestamp":"2026-12-03T09:05:00Z","severity":"ERROR","message":"Import failed","service":"catalog-import","environment":"staging","event":"catalog.import.completed","outcome":"failure","duration_ms":230,"run_id":"test-import-b","error_code":"upstream_unavailable"}
```

Query `jsonPayload.event="catalog.import.completed" AND jsonPayload.run_id="test-import-b"`. Compare the healthy and failed runs by their respective IDs. Include a fake token in the failure fixture and check the raw captured output for its absence, including serialized exception text.

[SDLC issue #23](https://github.com/opptra/sdlc-resources/issues/23), [shared runtime logger](https://github.com/opptra/sdlc-resources/blob/main/skeletons/_common/backend/app/logging.py), [OpenTelemetry Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/), and [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html).
