# Ticket Examples — Good vs Bad

## Epic (with Versioning + Meeting link)

### ❌ Bad
```
EPIC: Dashboard Filtering
Goal: Build filtering.
```

### ✅ Good
```
🏔 EPIC: E1 — Interactive Dashboard Filtering
Type: Epic | Priority: P1

Goal: Allow analysts to slice dashboard data by time, dimension, and scenario
      without leaving the dashboard view.

User Value: Reduces the need to rebuild reports for different time periods —
            analysts get answers in seconds instead of minutes.

Use Cases:
  - Filter all widgets by fiscal quarter for board reporting
  - Compare actuals vs budget for a specific region

Versioning:
  ✅ This Epic (MVP / V1): Date range filter, dimension filter, URL sharing
  🔜 Future (V2+): Cross-widget filter sync, saved filter presets, filter templates

Linked Stories: S1, S2, S3

Links:
  - PRD: Layout Engine – Full Feature Scope §Filtering
  - Figma: https://figma.com/file/abc — FilterPanel screen
  - Meeting: Transcript 2024-05-14 — Speaker 2 confirmed V1 scope
  - Other: Related Epic ADO#1275

Assumptions: Filters are dashboard-scoped, not account-global.
```

---

## User Story (Figma-driven, error messages, NO PRD link)

### ❌ Bad
```
STORY: User can filter data
Description: As a user, I want to filter so I can see what I want.
Gherkin:
  Scenario: Error
    Given an error occurs
    Then show error message
Links:
  - PRD: §3.2
  - Figma: Filter screen
```
Problems: Generic persona, placeholder error message, PRD link on story.

### ✅ Good
```
📖 STORY: S3 — Analyst filters dashboard by date range
Type: User Story | Priority: P1 | Effort: M | Epic: E1
Figma Component: FilterPanel / DateRangePicker

Description:
  As an Analyst,
  I want to filter all dashboard widgets by a custom date range,
  So that I can focus on a specific reporting period.

Gherkin:
  Scenario: Apply a valid date range
    Given I am on a dashboard with at least one widget
    When I select Jan 1 – Jan 31 in the date range picker
    Then all widgets refresh to show only data for that range
    And the active filter appears as a badge on the filter bar

  Scenario: Start date is after end date
    Given I am setting a date range filter
    When I set the start date later than the end date
    Then the user sees: "Start date must be before end date.
                         Please adjust your selection."

  Scenario: No data exists for selected range
    Given I apply a date range with no underlying data
    Then the user sees: "No data found for Jan 1 – Jan 31.
                         Try a different date range or check your data source."

Acceptance Criteria:
  - [ ] Date picker supports custom range and presets (Last 7d, MTD, QTD, YTD)
  - [ ] All widgets respond to the filter simultaneously
  - [ ] Filter state persists on page refresh
  - [ ] Invalid range shows specific, actionable error message
  - [ ] Error messages are never raw codes or "Something went wrong"

Links:
  - Figma: https://figma.com/file/abc — FilterPanel / DateRangePicker
  - Other: Depends on S1 (Widget data layer must support date params)

Dependencies: S1
Assumptions: Filter is per-dashboard. Global filters = V2.
```
Note: No PRD link on the story — PRD reference lives on E1 only.

---

## Component Coverage Check example

```
## ✅ Component Coverage Check

| Component / Screen         | Story/Ticket | Coverage |
|---|---|---|
| FilterPanel / DateRangePicker | S3        | ✅ Covered |
| FilterPanel / DimensionFilter | S4        | ✅ Covered |
| FilterPanel / SavedFilters    | —         | ⚠️ Missing — V2 per Epic, no ticket needed |
| FilterBar / ActiveBadge       | S3 AC     | ✅ Covered in AC |
| EmptyState / NoDataMessage    | S3 Gherkin | ✅ Covered |
| FilterPanel / ResetButton     | —         | ⚠️ Partial — no story written for reset behavior |

Missed components: 
  - FilterPanel / ResetButton → suggest: "S5 — Clear all active filters"
```

---

## Error Message Examples — Good vs Bad

### ❌ Bad error messages
- "An error occurred."
- "Something went wrong. Please try again."
- "Error: 422"
- "Invalid input."
- "Failed."

### ✅ Good error messages (in Gherkin)
```
Then the user sees: "We couldn't connect to NetSuite. 
                     Check your API credentials in Settings → Integrations and try again."

Then the user sees: "Export failed — this report has no data for the selected parameters.
                     Adjust your filters or check the data source."

Then the user sees: "Session expired. Please save your work and log in again."

Then the user sees: "Department is required. Please select a value before continuing."

Then the user sees: "File too large to export as a single PDF (max 50MB).
                     Try splitting across fewer reports or reducing the date range."
```

---

## Spike (unchanged, good example)

```
🔬 SPIKE: SP1 — Evaluate in-browser PDF preview rendering approach
Type: Spike | Priority: P0 | Effort: M | Timebox: 3 days

Question to Answer:
  What is the most reliable approach to render server-generated PDFs
  as in-browser previews with page navigation and issue detection?

Approach:
  1. Benchmark PDF.js for large paginated reports (100+ pages)
  2. Evaluate server-side thumbnail generation (latency vs quality)
  3. Prototype issue-badge overlay on preview pages

Output: ADR recommending preview approach per format. Unblocks S5, S9, S10.

Links:
  - Figma: https://figma.com/file/abc — PreviewModal
  - Other: Unblocks S5 (PDF preview before download)
```
