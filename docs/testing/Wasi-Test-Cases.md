# VisualSentinel — Wasi Ahbab test cases

These cases describe planned verification for the registry and run history. The course repository contains documentation and simulated workflow records. Execution has not been verified.

## TC-21 — Registry API validation

- Owner: Wasi Ahbab
- Requirements: FR-01, NFR-05
- Priority: High
- Preconditions: A registry API and test database are available, with a controlled test page and a valid name.
- Steps
  1. Submit a valid page name and URL.
  2. Submit a blank name and an invalid URL in separate requests.
  3. Retrieve the registry and check the stored records.
- Expected result: The valid request creates one page. Invalid requests return clear validation errors and create no additional records.
- Actual result: Pending execution.
- Status: Not run.

## TC-22 — Run retains its baseline version

- Owner: Wasi Ahbab
- Requirements: FR-08, FR-09
- Priority: High
- Preconditions: A registered page has an approved baseline version 1 and a stable comparison fixture.
- Steps
  1. Run a comparison using baseline version 1 and record the result.
  2. Approve a new baseline version 2.
  3. Retrieve the earlier run from history.
- Expected result: The earlier run still references version 1 and retains its original evidence, threshold, difference and status.
- Actual result: Pending execution.
- Status: Not run.

## Submission review

When execution is available, record the actual result, date and evidence for each case. Mark a case passed or failed only after comparing the observed result with the expected result.
