# WBS 4.4 — Reporting integration and security review

Owner: Wasi Ahbab

Scheduled: 17 December 2026

Prepared: 18 December 2026

Status: Draft integration design for the course workflow simulation

## Reporting handoff

- The history screen requests a list of runs, then opens the selected run by ID. The report screen uses that same ID and displays the stored page, timestamp, outcome, threshold, difference and baseline version.
- The backend checks access before returning run metadata or private evidence references. The report uses the baseline recorded with the run even if a newer baseline is active.
- Export uses the selected run and its available evidence. Show a clear message if evidence has expired or export fails. Keep the run record accessible according to the approved retention policy.
- Agree response fields and error states with Tasin before connecting the report UI. Muhit's shared loading, empty and error components should use the same states.

## URL and storage controls

- Accept only authorized HTTP(S) targets. Reject malformed URLs, credentials in URLs, and private, loopback or link-local destinations. Recheck resolved destinations and each redirect; enforce network restrictions at capture time.
- Keep screenshots and reports in private storage. Check permission for every read and export, and avoid exposing storage credentials or permanent public links.
- Restrict file access to the selected run's artifacts. Record failed or blocked requests clearly without reporting a successful comparison. Keep sensitive URL values and secrets out of logs.

## Planned verification

1. Open a stored run and export its report. Check that the page, time, outcome, threshold, difference and baseline version agree with the stored record.
2. Add a newer baseline and reopen the earlier run. Confirm its original evidence references remain unchanged.
3. Submit an internal destination and a redirect to one using controlled test fixtures. Confirm capture is blocked and no completed Pass is recorded.
4. Request another user's private evidence or export without permission. Confirm access is denied and no artifact is returned.
5. Check the report's loading, missing-evidence and failed-export states with the frontend team.

These are proposed integration and acceptance checks. No application implementation or test execution is claimed here.
