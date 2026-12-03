# Worked requirements-to-plan handoff

This example uses a fictional approval workflow and test path. In a real repository, reuse the product's terminology and confirm the actual entry point and command.

- **Ambiguous request.** Expired approvals should never send. The queue permits a send after the approval is accepted, so the important question is what happens if approval expires after enqueue and before dispatch.
- **Agreed requirement R-01.** Check expiry at dispatch. An approval that expires while queued must fail without calling the sender. Keep the decision in the existing product record.
- **Acceptance criterion AC-01.** Given an approved item already queued, when the dispatch worker runs after expiry, the item records the expiry outcome and sends zero outbound requests.
- **Slice D-01.** Enforce approval expiry at dispatch. Source is R-01. Verify AC-01 through the worker's normal dispatch entry point with a controlled clock and a capture sender. This slice has no dependency. Changing queue scheduling is outside its scope.
- **First check.** If the repository contains the example fixture, run `python -m pytest tests/worker/test_dispatch.py -k expires_before_dispatch`. The case should demonstrate the original failure on the baseline and pass after the change, asserting the expiry outcome and zero sends.
- **Evidence for delivery.** Record AC-01, the tested revision, the command, and its result. If no test can exercise the real dispatch seam, state that gap and identify the smallest seam needed before claiming verification.

For an already settled small change, record the criterion, one slice, and its focused check.
