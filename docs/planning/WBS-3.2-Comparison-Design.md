# WBS 3.2 — Comparison and run persistence design

Owner: Wasi Ahbab

Scheduled: 13–14 December 2026

Prepared: 16 December 2026

Status: Draft design for the course workflow simulation

## Comparison flow

1. Load the selected baseline and current capture for the same page and capture settings.
2. Reject missing images or mismatched dimensions with an error result.
3. Calculate the percentage of changed pixels and generate a difference image.
4. Apply the agreed threshold rule and record Pass, Fail, or Error. The boundary rule and default remain subject to SRS confirmation.

## Run record and API

- Store the run ID, page ID, baseline version, capture references, timestamp, threshold, measured difference, and outcome.
- Keep image references private and associate the result with the exact inputs used.
- Provide a way to create a run and retrieve its result by ID. Return a clear error when a requested run or image is unavailable.

## Acceptance notes

Cover unchanged images, a visible change, values at and around the threshold, and invalid inputs. A failed comparison must remain distinguishable from a passing run. Confirm the threshold rule and response fields before implementation.

This is a proposed design record. The comparison engine and API have not been implemented or tested in this entry.
