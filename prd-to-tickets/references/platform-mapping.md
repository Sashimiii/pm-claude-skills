# Platform Mapping Reference

This skill generates tickets using a **generic internal model** (Epic, Feature,
User Story, Bug, Chore, Spike) and then renders them using the vocabulary and
fields of whichever tool the user names. If the user hasn't said which tool
they use, ask once, or default to "Generic," which is safe to paste into
anything.

## Ticket Type Mapping

| Generic Type | Azure DevOps | Jira | Asana | Notion | Linear | Trello / ClickUp / Monday | Generic |
|---|---|---|---|---|---|---|---|
| Epic | Epic | Epic | Project or Milestone | "Epic" status/tag on a page | Project | Board / List / Group | Epic |
| Feature | Feature | Story (or Epic if org has no Feature level) | Task (parent) | Sub-page under Epic | Project milestone or large issue | Card / Task | Feature |
| User Story | User Story | Story | Task | Page | Issue | Card | Story |
| Bug | Bug | Bug | Task (tagged "Bug") | Page (tagged "Bug") | Issue (labeled Bug) | Card (labeled Bug) | Bug |
| Chore | Task | Task | Task | Page | Issue (labeled Chore) | Card | Task |
| Spike | Task (labeled Spike) | Spike (if enabled) or Task | Task (tagged "Research") | Page (tagged "Research") | Issue (labeled Spike) | Card | Spike |

## Field Mapping

| Generic Field | Azure DevOps | Jira | Asana | Notion | Linear | Generic |
|---|---|---|---|---|---|---|
| Priority | Priority (1-4) | Priority (Highest-Lowest) | Priority field/tag | Select property | Priority (No urgency-Urgent) | Keep P0-P4 |
| Effort | Effort / Story Points | Story Points | Custom field or none — note effort in description | Select or number property | Estimate (points) | Keep S/M/L/XL |
| Epic link | Parent link | Epic Link field | Parent task | Relation property | Parent issue | "Epic:" line in description |
| Links (PRD/Figma/etc.) | Hyperlinks in Description | Hyperlinks in Description, or Web Links | Hyperlinks in task description | Relation or URL property | Hyperlinks in Description | Hyperlinks in description |

## How to Apply This

1. Keep generating tickets with the generic templates in SKILL.md — don't
   change the authoring workflow.
2. When rendering the `Type:` line, substitute the platform-native name from
   the table above (e.g. a Jira user asking for a "Chore" ticket sees
   `Type: Task`).
3. When rendering `Effort:`, use the platform-native label (e.g.
   `Story Points: 5` for Jira instead of `Effort: M` — use this rough scale:
   S = 1-2, M = 3-5, L = 8, XL = 13+).
4. If the platform has no native field for something (e.g. Asana has no
   built-in "Priority" on free plans), keep the info in the description as
   plain text rather than dropping it.
5. If the user says "Generic" or doesn't name a tool, use the templates
   exactly as written in SKILL.md — they're designed to paste cleanly into
   almost anything as Markdown.
