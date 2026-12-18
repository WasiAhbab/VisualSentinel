# WBS 4.1 — History and reporting design

Owner: Wasi Ahbab

Scheduled: 16 December 2026

Prepared: 16 December 2026

Status: Draft design for the course workflow simulation

## History flow

1. Show recent runs with the page, time, baseline version, and outcome.
2. Allow users to open a run and view its recorded measurements and available images.
3. Provide an empty state when there are no runs and an error state when history cannot be loaded.

## API and retention

- Provide a way to list runs and retrieve one run by ID, with page filtering where needed.
- Apply access checks before returning run details or private image references.
- Keep retention limits configurable until the team confirms the approved period and storage rules. Record what happens when evidence expires.

## Report and export

Build the report from the stored run and its original baseline reference. Include the page, time, outcome, threshold, measurement, and available evidence. Offer an export action and show a clear error if the report cannot be generated. Confirm the required file format with the team.

## Acceptance notes

A user should be able to revisit a stored run and export its available report data. Missing or expired evidence should be clearly identified.

This is a proposed design record. The history API, report UI, and export have not been implemented or verified in this entry.
