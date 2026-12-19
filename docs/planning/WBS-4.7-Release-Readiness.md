# WBS 4.7 — Release readiness and defect review

Owner: Wasi Ahbab

Scheduled: 19–20 December 2026

Prepared: 19 December 2026

Status: Release candidate planning draft for the course workflow simulation

## Defect review

Review the findings from Sneha's WBS 4.5 and Sabiha's WBS 4.6 before recording fixes. No confirmed defects or verified fixes are recorded in this draft.

| Area | Review focus | Action if a defect is confirmed |
| --- | --- | --- |
| Registry and capture | Invalid URLs, blocked destinations, capture timeout | Record reproduction steps and expected errors; correct validation or timeout handling. |
| Comparison | Unchanged images, threshold boundary, mismatched dimensions | Check the calculation and error path; repeat the affected fixture checks. |
| History and report | Selected run, original baseline, export and missing evidence | Correct the API/UI handoff and verify the same run opens and exports. |
| Interface | Loading, empty and error states; keyboard navigation | Coordinate UI fixes with Tasin and Muhit; check focus and responsive layouts. |
| Private storage | Unauthorized evidence access and export | Block access, review storage references and retest with an unauthorized account. |

## Release candidate review

1. Record each confirmed defect with its owner, reproduction steps, expected result and evidence link.
2. Prioritize blockers affecting the core workflow or private data. Record remaining limitations and their impact.
3. After fixes, ask the testers to repeat affected checks and the core regression workflow under WBS 4.8 and 4.9.
4. Review the report and demo guide against the approved MVP scope. Mark the candidate ready only after critical issues are resolved and acceptance evidence is available.

## Open items for 20 December

- Review tester findings and record any verified fixes.
- Confirm the release candidate and final documentation status with the team.
- Keep the submission checklist open until the required checks have been run.

This document records planned review and release steps. Application fixes, test execution and release approval are pending evidence.
