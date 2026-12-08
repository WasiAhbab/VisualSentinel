# WBS 1.1 — SRS Decision Review Draft

**Owner:** Wasi Ahbab  
**Prepared:** 9 December 2026  
**Status:** Draft; awaiting verification against the source SRS and team approval  
**Planning reference:** VisualSentinel Project Management Plan, deadline 21 December 2026

## Scope of this review

WBS 1.1 calls for reviewing the SRS, resolving decisions D-01–D-09, and defining MVP acceptance. The SRS file itself is not present in this repository checkout. This draft records the proposals already stated in the project plan and identifies what must be checked when the team supplies the SRS. It does not resolve or approve any decision.

## Decision review register

| Decision reference | Topic available from the project plan | Plan proposal to verify | Review status |
| --- | --- | --- | --- |
| D-01 | Different image dimensions and failed attempts | Reject mismatched image dimensions; report failed captures/comparisons as errors rather than passes. | Pending source SRS and team confirmation |
| D-02 | Difference threshold | Calculate changed-pixel percentage; proposed range 0–100% inclusive, default 1%, with the boundary inclusive. | Pending source SRS and team confirmation |
| D-04 | Page removal and history | Prefer archive over destructive deletion and preserve historical runs. Retention period and storage limit remain open. | Pending source SRS and team confirmation |
| D-03, D-05–D-09 | Exact topics and wording are not available in this checkout | Retrieve each decision from SRS v1.0 before proposing a resolution; do not infer its ID or approval. | Pending source SRS |

Other project-plan questions requiring confirmation include authentication and access to stored screenshots/reports, retention and storage limits, report format and included evidence, capture browser/viewport/font/wait condition, URL safety, and deployment. The SRS must determine which of these correspond to D-03 and D-05–D-09.

## Proposed MVP acceptance draft

Subject to SRS review and approval, the MVP should be considered acceptable when:

1. A user can register an authorized page with validated name and URL details.
2. A baseline can be captured and its identity/time recorded; a comparison cannot run without an approved baseline.
3. A run captures the current page, compares it with the intended baseline using the approved threshold, and reports Pass, Fail, or Error according to the approved rules.
4. The result includes the approved difference measurement and available baseline, current, and difference evidence; errors are not presented as passes.
5. Completed run metadata and evidence remain associated with the exact page and baseline used and can be revisited through history.
6. The approved report can be produced from stored evidence and contains the fields and artifacts agreed in the SRS.
7. The planned functional, boundary, error, privacy, compatibility, and regression cases are executed and actual outcomes are recorded. Planned tests alone do not count as passed tests.

These are acceptance proposals derived from the project plan, not approved requirements or evidence of implemented functionality.

## Inputs needed to complete WBS 1.1

- Add the authoritative SRS v1.0 to the repository or link its approved location.
- Review the exact text for D-01 through D-09 with the team and record each decision, approver, date, and rationale.
- Confirm the MVP scope and acceptance criteria against the SRS and the instructor's no-application-code instruction.
- Update this draft after review; retain pending items explicitly until an authorized decision is made.

## Work evidence

This file is a planning/review draft for the course Git workflow. It is not evidence that the application, tests, or decisions have been completed or approved.
