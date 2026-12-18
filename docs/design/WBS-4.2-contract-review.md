# Report and history UI review against the backend contract

Reviewer: MD Tasin Sayed
Prepared: 18 December 2026
Status: Draft, not yet discussed with Wasi

## What was reviewed

- Backend design records: WBS 2.4, 3.2, 3.5, 4.1 and 4.4.
- UI: WBS 4.3 specification, WBS 1.3 wireframe and the WBS 4.2 frames.
- Test cases TC-08 and TC-09 in the Project Management Plan.

There is no application code, and the SRS is not in the repository, so nothing here has been run or checked against the SRS.

## Verdict

The screens cannot be connected yet. The records describe behaviour but define no endpoint paths, response fields, status codes or error format. WBS 4.4 says to agree these with Tasin before connecting the report UI.

## Contract gaps (to agree with Wasi)

1. **Response schema.** Define list-runs and get-run: paths, field names, types, nullable fields, status codes, error body.
2. **Error runs.** The run record (3.2) has no error reason, but 3.5 requires showing one. Difference must be empty for an error. Confirm whether Error runs appear in history: 3.2 records Error as an outcome, while plan section 6.1 says failed attempts may be logged separately.
3. **Difference image.** 3.2 generates it, but the listed run record holds only "capture references". Return baseline, current and difference references, each with an availability status.
4. **Page name and URL.** The run record holds only a page ID. History and report need name and URL, ideally as they were at run time.
5. **Private images.** Say how the UI loads them (short-lived URL or authorised endpoint) and return different responses for expired evidence and denied access.
6. **Export.** No endpoint, file format or failure response is defined. The plan proposes PDF.
7. **Filtering and paging.** Only page filtering is described. The UI also needs result filter and date sort, and paging if the list can grow.
8. **Capture settings.** 3.1 records them for comparison, but the run record does not list them, so the report cannot show browser or viewport.
9. **Dashboard totals.** No endpoint returns page or result counts. Either add one, or confirm the UI may count from complete page and run lists.

## UI specification mismatches

| Source | Issue | In the WBS 4.2 frames |
| --- | --- | --- |
| 4.3 history columns | No baseline version, which 4.1 requires | Added |
| 4.3 history columns | No threshold, which TC-08 compares | Added |
| 4.3 status filter | Pass and Fail only; no Error | Pass, Fail and Error are the outcomes |
| 4.3 recent runs | "Diff detected" is not a backend outcome | Not used |
| 2.3 badge | Fail and Error share the danger style | Error is amber and labelled |
| 1.3 result wireframe | "Changed pixels N" is not in the run record | Not shown on the report |

The WBS 4.3 checklist also marks building and integration checks as done, while its own status says specification only. Muhit should confirm the wording.
