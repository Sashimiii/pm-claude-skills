# Default Personas

When a PRD does not define user roles, use these defaults and flag the assumption.

## Standard Personas

| Persona | Who they are | Typical goals |
|---|---|---|
| **Admin** | Internal power user, configures the system | Control, auditability, bulk actions |
| **Planner** | Finance/ops user doing budgeting & forecasting | Speed, accuracy, data entry efficiency |
| **Analyst** | Reviews data, builds reports, explores trends | Flexibility, drill-down, export |
| **Viewer** | Read-only stakeholder | Simple, clean, fast loading |
| **Developer** | Internal builder integrating or extending | APIs, docs, reliability |
| **End User** | General product user with no admin rights | Ease of use, clarity, low friction |

## Usage

In a User Story, if the PRD says "the user can..." with no role specified:
- Default to **End User** for UI interactions
- Default to **Admin** for configuration/settings actions
- Default to **Analyst** for reporting/export actions
- Flag: `Assumed: [Persona]. Override if needed.`
