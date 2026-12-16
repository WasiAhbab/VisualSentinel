# WBS 2.4 — Baseline design

Owner: Wasi Ahbab
Scheduled: 12 December 2026
Prepared: 16 December 2026
Status: Draft design for the course workflow simulation

## User flow

1. Open a registered page and request a baseline capture.
2. Show a preview and capture time. Let the user confirm or cancel.
3. Save the confirmed capture as a new version. Show the active version and make earlier versions available for review.
4. Show a clear empty state when no baseline exists and an error with a retry option when capture or saving fails.

## Proposed API and data

- Create a baseline for a page, retrieve its active baseline, and list its versions.
- Keep the baseline ID, page ID, version, capture time, approval state, and private storage reference together.
- Store images in private storage. Return image access only after checking the requesting user's permission.
- Save a new version without overwriting the previous image. If storage fails, do not mark the version active.

## Acceptance notes

A user should be able to identify which version is active and revisit an earlier version. Cancelling a preview should leave the active version unchanged. Confirm the exact API paths, access rules, and approval behavior with the team before implementation.

This is a proposed design record. Application behavior has not been implemented or verified by this document.
