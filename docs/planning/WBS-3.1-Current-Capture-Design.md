# WBS 3.1 — Current capture and controlled fixtures

Owner: Wasi Ahbab

Scheduled: 13 December 2026

Prepared: 16 December 2026

Status: Draft design for the course workflow simulation

## Capture flow

1. Receive the registered page and the intended capture settings.
2. Validate that the target is authorized and that its URL meets the agreed safety rules.
3. Capture the page using the same viewport and wait conditions as the selected baseline.
4. Record the PNG reference, capture time, page ID, and settings for the comparison step.
5. Return a clear error if the page is blocked, unavailable, or times out. Do not record a failed capture as a successful one.

## Controlled fixtures

Prepare a stable local page, a page with one deliberate visual change, and a page that returns an error or times out. Keep the fixture inputs and expected outcomes documented so repeated captures can be compared consistently.

## Acceptance notes

Repeated captures of the stable fixture should use the same settings. The changed fixture should produce a distinct image, and the failure fixture should produce an error record. Confirm browser settings and timeout limits against the source requirements.

This is a proposed design record. No capture or fixture execution is claimed.
