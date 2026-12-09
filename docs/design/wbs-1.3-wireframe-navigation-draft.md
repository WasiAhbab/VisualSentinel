# VisualSentinel — WBS 1.3 Wireframe and Navigation Draft

**Owner:** Tasin  
**WBS:** 1.3, Design wireframes and navigation  
**Status:** Draft for design review  
**Prepared:** 8 December 2026

## Purpose and scope

Sketch the core user path for the VisualSentinel MVP: register an authorized website, capture its approved baseline, run a visual comparison, inspect the outcome and evidence, and revisit prior runs. These are structural wireframes; visual styling and implementation details are out of scope.

The project plan names the dashboard, page registry, Run Test, history, and report UI. The SRS decisions D-01–D-09 are still to be confirmed, so proposed values and policy-dependent actions below remain subject to approval.

## Navigation outline

```text
Dashboard
├── Add page ───────────────────────> Page Registry / Add Page
├── Registered page ────────────────> Page Detail
│   ├── Capture baseline ───────────> Baseline preview / confirmation
│   └── Run test ───────────────────> Run Test
├── Recent run ─────────────────────> Comparison Result
│   ├── View history ───────────────> History (page filtered)
│   └── Export report ──────────────> PDF report download
└── View all history ───────────────> History
    └── Select a run ──────────────> Comparison Result / Run Detail
```

Persistent primary navigation: **Dashboard · Pages · History**. On narrow screens, collapse it into a labeled menu while keeping the current section and primary action visible.

## Low-fidelity wireframes

### 1. Dashboard

```text
┌ VisualSentinel ─────────────────────────────────────────────────────┐
│ Dashboard     Pages     History                         [Add page]  │
├─────────────────────────────────────────────────────────────────────┤
│ Overview                                                            │
│ [Registered pages: N]  [Latest run: status]  [Needs baseline: N]    │
│                                                                     │
│ Recent activity                                      [View history] │
│ Page          Last run        Difference       Status       Action  │
│ Example A     date / time     X%               Pass/Fail     [Open] │
│ Example B     date / time     —                Not run       [Open] │
│                                                                     │
│ Empty state: No pages yet. [Add your first page]                    │
└─────────────────────────────────────────────────────────────────────┘
```

Show only summary values supported by stored data. A page without a completed run or baseline gets a clear next step; do not imply that an unrun page passed.

### 2. Pages: registry and page detail

```text
┌ Pages ─────────────────────────────────────────────── [Add page] ──┐
│ Name          URL                 Baseline       Last run   Actions │
│ Example A     https://…           Captured …     Pass       [Open]  │
│ Example B     https://…           Needed         Not run    [Open]  │
└────────────────────────────────────────────────────────────────────┘

Page detail (open a row)
┌ Example A ──────────────────────────────────────────────────────────┐
│ URL · registration details                         [Edit] [Run test]│
│ Baseline: captured date/time                                      │
│ [Baseline screenshot preview]                 [Capture baseline]   │
│ Recent runs                                                       │
└────────────────────────────────────────────────────────────────────┘
```

**Add/Edit Page form:** page name, authorized HTTP(S) URL, inline validation, Save, Cancel. For a new page, explain that a baseline is needed before comparison and offer **Save page** then **Capture baseline**. Destructive delete/archive behavior is held until the D-04 policy is approved; do not present an irreversible delete as the default.

### 3. Run Test

```text
┌ Run visual test ────────────────────────────────────────────────────┐
│ Page: Example A (URL)                                               │
│ Baseline: captured date/time                                        │
│ Difference threshold: [ 1 ] %   (proposed default; confirm D-02)    │
│ Capture settings: configured browser / viewport / wait condition   │
│                                                                     │
│ [Run test]                                           [Cancel]       │
└────────────────────────────────────────────────────────────────────┘
```

Disable or replace the run action with an explanation if the page has no baseline. Validate the threshold at the field and keep the approved boundary rule visible. The plan proposes a 0–100% range, inclusive, with a 1% default; label these as pending until D-02 is confirmed.

### 4. Comparison result

```text
┌ Run result ─────────────────────────────────────────────────────────┐
│ Example A · date/time                         [Pass / Fail / Error] │
│ Difference X% · threshold Y% · changed pixels N                     │
│                                                                     │
│ [Baseline]          [Current screenshot]          [Difference view] │
│                                                                     │
│ [Back to page]     [View history]                 [Export PDF]      │
└────────────────────────────────────────────────────────────────────┘
```

Keep the three evidence views easy to distinguish and label them. Show the result metadata beside the status. **Error** is a separate state from Pass/Fail: timeouts, capture failures, missing baselines, and image-size mismatches must explain what happened and must never appear as a completed Pass. Export is available only when the required run evidence exists; the PDF format is proposed in the plan and remains subject to decision.

### 5. History and run detail

```text
┌ History ────────────────────────────────────────────────────────────┐
│ Page [All ▾]     Status [All ▾]                 (optional filters)  │
│ Page          Date/time      Threshold    Difference    Status      │
│ Example A     date/time      Y%           X%            Pass [Open] │
│ Example A     date/time      Y%           X%            Fail [Open] │
│                                                                     │
│ Empty state: No completed runs yet. [Go to Pages]                   │
└────────────────────────────────────────────────────────────────────┘
```

Selecting a row opens the same Comparison Result view for that stored run. Keep the record tied to the exact baseline and artifacts used for it. Show a clear error or unavailable-evidence state if a screenshot cannot be retrieved; do not silently substitute a newer baseline. Retention and page archive behavior need confirmation before describing how long records remain available.

## Shared interaction and state notes

- **Loading:** keep the section title and context visible; identify the action in progress (for example, “Capturing baseline…” or “Comparing screenshots…”).
- **Empty:** explain what is missing and provide one next action, such as Add page, Capture baseline, or Go to Pages.
- **Validation:** place a readable message beside the affected field; preserve entered values where safe.
- **Failure:** state which step failed and offer a safe retry or return path. Do not create a Pass or a completed comparison record from a failed capture/comparison.
- **Accessibility:** use labeled controls, keyboard-accessible navigation and actions, visible focus, semantic table headings, and status text/icons so color is not the only signal.
- **Responsive behavior:** keep page identity, result status, difference, and primary action visible; allow tables to become stacked records or scroll within their own region on small screens.
- **Privacy and URL safety:** use team-authorized targets only; do not expose private screenshots or report links publicly. URL/redirect restrictions and storage access follow the architecture and approved decisions.

## Open decisions to confirm before implementation

1. Confirm threshold formula, default, and inclusive-boundary behavior (the plan proposes exact changed-pixel percentage and 1%).
2. Confirm handling for different image dimensions and failed attempts.
3. Confirm whether authentication is in the MVP and who can access stored screenshots/reports.
4. Confirm page delete versus archive, history retention, and storage limits.
5. Confirm report format and which screenshot evidence is included.
6. Confirm the capture browser, viewport, font, and wait condition shown to users.

## Review handoff

Review this navigation and screen coverage with Wasi against the approved architecture/API contract; align reusable patterns with Muhit’s component inventory; then revise after D-01–D-09 are resolved. This is a proposed design artifact, not evidence that the interface has been implemented or tested.
TASin
