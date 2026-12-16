# WBS 3.5 — Run workflow integration design

Owner: Wasi Ahbab

Scheduled: 15 December 2026

Prepared: 16 December 2026

Status: Draft design for the course workflow simulation

## User flow

1. From a registered page, show the selected baseline and allow the user to start a visual check.
2. Send the page and baseline identifiers to the backend. Disable repeated submissions while the request is pending.
3. Show progress while capture and comparison are running.
4. Display the outcome, difference measurement, and available baseline, current, and difference images.
5. If the run fails or no baseline exists, show the reason and an appropriate next action.

## Integration notes

The frontend should use the run ID returned by the backend to retrieve the result. Agree on status names and response fields with the UI team before connecting the screens. Preserve the selected page and baseline when showing a result.

## Acceptance notes

The flow should cover a successful run, a visual difference, a missing baseline, and a capture error. A failed request should leave the user able to retry without creating duplicate runs.

This is a proposed design record. No frontend integration or test execution is claimed.
