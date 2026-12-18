# WBS 4.2: Dashboard, history and report UI components

Owner: MD Tasin Sayed
Scheduled: 16 December 2026
Prepared: 18 December 2026
Status: Design draft for the course workflow simulation. No application code or tests.

## Figma frames (page "Page- TASIN", 1280×800)

- [05 · Dashboard](https://www.figma.com/design/zinHwGfeED5DwyIXiCoGfj/VisualSentinel-%E2%80%94-Page-Registry---Baselines?node-id=53-2)
- [06 · Run history](https://www.figma.com/design/zinHwGfeED5DwyIXiCoGfj/VisualSentinel-%E2%80%94-Page-Registry---Baselines?node-id=53-82)
- [07 · Run report](https://www.figma.com/design/zinHwGfeED5DwyIXiCoGfj/VisualSentinel-%E2%80%94-Page-Registry---Baselines?node-id=53-173)

The frames are grouped layers with editable text. They are not Figma components yet.

## Components

| Component | Used on | Shows | Contract source |
| --- | --- | --- | --- |
| Stat card | Dashboard | Registered pages; pages whose latest run passed, failed or errored | None yet (review item 9) |
| Recent runs table | Dashboard | Page, time, baseline version, difference and threshold, result | WBS 4.1 |
| Filter bar | History | Page, result, sort, clear | WBS 4.1 covers page filtering only |
| Run history table | History | Page, time, baseline version, threshold, difference, result | WBS 3.2, 4.1; test TC-08 |
| Result badge | All three | Pass, Fail, Error (text and colour) | WBS 3.2 |
| Run summary | Report | Result, difference, threshold, baseline version, time | WBS 4.4 |
| Evidence panel | Report | Baseline used by the run, current capture, difference image | WBS 3.2, 4.4 |
| Export button | Report | Exports the selected run | WBS 4.1, 4.4; format not confirmed |

## States

- Drawn on frame 07: report loading, export failed, evidence unavailable.
- Not drawn: dashboard and history loading, empty and error states (specified in WBS 4.3); access denied; report view for an Error run.
