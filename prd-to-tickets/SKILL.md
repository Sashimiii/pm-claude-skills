---
name: prd-to-tickets
description: >
  Converts a PRD (PDF, Word, text), Figma design, and/or meeting transcripts
  into ready-to-use tickets for any project tracker — Jira, Azure DevOps,
  Asana, Notion, Linear, Trello, ClickUp, monday.com, or plain Markdown —
  in FAST mode. Use this skill whenever the user shares a PRD, product spec,
  requirements doc, Figma link, meeting transcript, or any combination — and
  wants to generate Epics, User Stories, Features, Bugs, Chores, or Spikes.
  Also triggers when the user says things like "write tickets from this doc",
  "turn this PRD into stories", "generate Jira tickets", "generate ADO
  tickets", "break this into epics", "create user stories from this design",
  or "use this transcript for tickets." Always use this skill when a product
  document + ticket generation is involved — even if the user only shares
  part of a PRD, a single Figma screen, or a raw meeting transcript.
---

# PRD → Tickets (FAST Mode)

## Overview

This skill reads a PRD, Figma design, and/or meeting transcript, critiques
inline, and immediately generates ready-to-use tickets — no Q&A gate, no
waiting. Assumptions are made boldly and flagged on each ticket for override.

Tickets are generated once, using a generic internal model, then rendered in
the vocabulary of whatever tracker the user actually uses (Jira, Azure
DevOps, Asana, Notion, Linear, Trello, ClickUp, monday.com — or plain
Markdown if the user doesn't use any of these, or hasn't said).

**Accepted inputs (any combination):**
- PRD document (PDF, DOCX, or pasted text)
- Figma URL or connected Figma file (read via MCP if available)
- Meeting transcript (pasted text or document)

**Output:** Structured tickets ready to paste into the user's tracker, plus
a critique, design component audit, and design gap analysis.

---

## Step 0 — Identify the Target Platform

Before generating anything, determine which tracker the tickets are for:

- If the user already named one (in this message or earlier in the
  conversation — e.g. "generate Jira tickets," "for our Asana board"), use it.
- If a connected MCP tool for a tracker (Jira/Atlassian, Asana, Linear,
  monday.com, etc.) is available and the user implies they want tickets sent
  there, use that platform.
- Otherwise, ask once, briefly: *"Which tool are these tickets for — Jira,
  Azure DevOps, Asana, Notion, Linear, Trello/ClickUp/monday.com, or just
  generic Markdown?"* Don't block on this if the user has clearly already
  moved on to reviewing content — default to **Generic** and mention the
  assumption in one line.

See `references/platform-mapping.md` for how generic ticket types and fields
(Epic, Feature, Effort, etc.) map onto each platform's native vocabulary.
The authoring workflow below never changes — only the rendered labels do.

---

## Step 1 — Ingest & Parse All Sources

### 1a — PRD
Extract:
- **Goal / Problem statement** — what user pain is being solved
- **Personas / Roles** — who uses this (infer if not stated)
- **Versions / Phases / Releases** — explicitly identify V1/MVP vs V2/V3 scope
- **Features / Capabilities** — what the system does, per version
- **Constraints** — tech, timeline, scope limits
- **Out of scope** — what is explicitly excluded

### 1b — Figma (if provided)
If a Figma URL or connected file is available:
- List every distinct screen, component, and modal identified
- Note UI states visible per component: empty, loading, error, success, disabled
- Identify interactive elements: buttons, forms, dropdowns, toggles, modals
- Flag anything designed that is NOT in the PRD
- Flag any PRD feature that has NO corresponding design component

Produce a **Component Inventory** before tickets are generated:
```
## 🧩 Figma Component Inventory

Screens found: [list]
Components found: [list all interactive elements, forms, modals]
States found per component: [component → states visible]
⚠️ Designed but NOT in PRD: [list]
⚠️ In PRD but NOT designed: [list — will become tickets with "design needed"]
❓ Low confidence / ambiguous components: [list]
```
This inventory drives user story creation — every component and state
becomes at least one user story or acceptance criterion.

### 1c — Meeting Transcript (if provided)
Extract:
- Feature decisions made in the meeting
- Edge cases or behaviours discussed verbally but not in the PRD
- Open questions raised but not resolved
- Names / ownership assignments mentioned
- Any scope clarifications (e.g. "that's V2", "not for now")

Transcript content is used to:
1. Enrich ticket descriptions and Gherkin scenarios
2. Resolve PRD ambiguities
3. Supply the "Meeting" link on Epics only (not on stories)

---

## Step 2 — Inline Critique (embedded, not a gate)

Do NOT ask questions before generating tickets.
Produce a **Critique Block** at the top — short, punchy, 3 lenses.
Max 3 bullets per lens. Flag only things that materially affect ticket quality.

```
## ⚡ FAST Critique

🔵 Product
- [finding]

🔴 Dev
- [finding]

🟡 QA
- [finding]

💡 Assumptions made: [list key assumptions applied to tickets below]
```

**Product lens — flag:**
- Missing personas or unclear who benefits
- Undefined success metrics
- Scope that will obviously grow beyond current version (flag as "scope risk")
- Contradictions between PRD sections or between PRD and transcript

**Dev lens — flag:**
- No data model or API hints for complex features
- Missing error/edge case handling
- Ambiguous performance expectations
- External dependencies not called out

**QA lens — flag:**
- Requirements with no testable outcome
- Missing error states in UI flows
- No mention of accessibility, permissions, or security

---

## Step 3 — Design Gap Analysis (only if Figma provided)

```
## 🎨 Design Review

Completeness: [MVP only / Partial / Full]

✅ In PRD + Designed: [list]
⚠️  In PRD but NOT designed: [list] → tickets generated with "design needed"
🆕 Designed but NOT in PRD: [list] → flagged as scope risk
❓ Low confidence matches: [list]
```

---

## Step 4 — Generate Tickets

Generate ALL tickets immediately. Do not wait for user input.

### VERSION SCOPING RULES — CRITICAL

- **Only generate user stories for the requested version** (default: MVP / V1)
- Future versions (V2, V3, Phase 2+) are acknowledged in the Epic's
  Versioning block but DO NOT get their own user stories unless explicitly asked
- If the PRD has no explicit versioning, infer MVP scope from:
  - What is designed in Figma
  - What was confirmed in the meeting transcript
  - What is marked P0/P1 priority
- Flag any story that was pushed to a future version with a note in the Epic

### FIGMA-DRIVEN STORY RULES — CRITICAL

When Figma is provided, user stories must be derived from the design, not the PRD:
- Every distinct screen → at least one story
- Every interactive component (form, button, modal, dropdown) → one or more stories
- Every visible UI state (empty, error, loading, success, disabled) → at minimum
  an acceptance criterion; complex states get their own Gherkin scenario
- Components that appear in Figma but not in the PRD → still get a story,
  flagged with "Found in design, not in PRD — confirm scope"
- PRD features with no Figma component → ticket generated with "design needed"
  in the Figma link field

### ERROR MESSAGE RULES — CRITICAL

For any user story where an error scenario exists (form validation, network
failure, empty state, permission denied, invalid input, timeout, etc.):
- Write a specific, user-friendly error message in the Gherkin scenario
- Do not write generic messages like "An error occurred"
- Error messages must: state what went wrong, why, and what the user can do next
- Format: `"[What happened]. [Why if helpful]. [Action to take.]"`
- Examples:
  - ✅ "No data found for Department = HR in Q2 FY26. Try a different period or check your filters."
  - ✅ "We couldn't connect to NetSuite. Check your credentials in Settings and try again."
  - ✅ "This field is required. Please enter a value before saving."
  - ✅ "Export failed — the file is too large for a single PDF. Try splitting into fewer reports."
  - ❌ "Something went wrong."
  - ❌ "Error: invalid input."

### Ticket Type Decision Rules

| Type | Use when |
|---|---|
| **Epic** | A theme or major feature area grouping multiple stories |
| **Feature** | A distinct, shippable capability (smaller than Epic) |
| **User Story** | A user-facing behaviour or interaction |
| **Bug** | A defect, broken expectation, or inconsistency found in the PRD/design |
| **Chore** | Non-user-facing: refactor, config, infra, dependency upgrade |
| **Spike** | Research or investigation needed — no implementation yet defined |

These are the skill's internal, generic types. When rendering the `Type:`
line on a ticket, substitute the target platform's native name using
`references/platform-mapping.md` (e.g. "Chore" renders as `Type: Task` for
a Jira user).

Always show the reasoning: `[Type chosen because: ...]`

---

### Epic Template

```
---
🏔 EPIC: [Title]
Type: Epic
Priority: [P0–P4]
Goal: [One sentence — what capability this delivers]
User Value: [Why this matters to the end user]
Use Cases:
  - [Use case 1]
  - [Use case 2]

Versioning:
  ✅ This Epic (MVP / V1): [what is in scope — high level]
  🔜 Future (V2+): [what is deferred — high level, no stories written]

Linked Stories: [list story IDs/titles — MVP only]

Links:
  - PRD: [section title or URL — "N/A" if not provided]
  - Figma: [screen name or URL — "design needed" if not provided]
  - Meeting: [transcript reference or date — omit if no transcript provided]
  - Other: [any related tickets, Slack threads, etc. — omit if none]

Assumptions: [Any bold assumptions made — override if wrong]
---
```

---

### User Story Template

```
---
📖 STORY: [Title]
Type: User Story
Priority: [P0–P4]
Effort: [S / M / L / XL]
Epic: [Parent epic title]
Figma Component: [Exact component/screen name this story maps to]

Description:
  As a [persona],
  I want [action],
  So that [benefit].

Gherkin:
  Scenario: [Happy path]
    Given [precondition]
    When [action]
    Then [expected result]

  Scenario: [Error / edge case]
    Given [precondition]
    When [action that causes error]
    Then the user sees: "[User-friendly error message — specific, actionable]"

Acceptance Criteria:
  - [ ] [Criteria 1]
  - [ ] [Criteria 2]
  - [ ] [Criteria 3]
  - [ ] Error states show user-friendly messages (not raw errors or codes)

Links:
  - Figma: [screen name or URL with component appended — "design needed" if missing]
  - Other: [related tickets, API specs — omit if none]

Dependencies: [Other stories or systems this relies on, or "none"]
Assumptions: [e.g. "Assumed: Admin role only. Override if needed."]
---
```

Note: PRD links are NOT included on individual user stories.
PRD reference lives on the Epic only.

---

### Feature Template

```
---
⚙️ FEATURE: [Title]
Type: Feature
Priority: [P0–P4]
Effort: [S / M / L / XL]
Epic: [Parent epic title]
Figma Component: [Component name or "design needed"]

Description: [What this feature does and why]

Acceptance Criteria:
  - [ ] [Criteria 1]
  - [ ] [Criteria 2]
  - [ ] Error messages are user-friendly and actionable

Links:
  - Figma: [screen name or URL — "design needed" if not provided]
  - Other: [related docs — omit if none]
Assumptions: [Bold assumptions made]
---
```

---

### Bug Template

```
---
🐛 BUG: [Title]
Type: Bug
Priority: [P0–P4]

Description: [What is broken or inconsistent — found in PRD or design]
Steps to Reproduce:
  1. [Step]
  2. [Step]
Expected: [What should happen]
Actual: [What currently happens or is defined incorrectly]
Links:
  - Figma: [screen name or URL — "N/A" if not applicable]
  - Other: [any related tickets or references — omit if none]
---
```

---

### Chore Template

```
---
🔧 CHORE: [Title]
Type: Chore
Priority: [P0–P4]
Effort: [S / M / L / XL]

Description: [What needs to be done and why — no user-facing impact]
Done When: [Simple 1-2 line completion signal]
Links:
  - Figma: [N/A for most chores — include if UI-related]
  - Other: [related tickets, tech debt notes — omit if none]
---
```

---

### Spike Template

```
---
🔬 SPIKE: [Title]
Type: Spike
Priority: [P0–P4]
Effort: [S / M / L / XL] ← time-boxed research budget

Question to Answer: [Specific question this spike resolves]
Approach: [How to investigate]
Output: [What artifact or decision this produces]
Timebox: [e.g. 2 days]
Links:
  - Figma: [screen name or URL — "N/A" if not applicable]
  - Other: [tickets this spike unblocks — omit if none]
---
```

---

## Step 5 — Component Coverage Check

After all tickets are generated, produce a **Coverage Check** table that
verifies every Figma component has been addressed:

```
## ✅ Component Coverage Check

| Component / Screen | Story/Ticket Assigned | Coverage |
|---|---|---|
| [Component name] | [S1, S2] | ✅ Covered |
| [Component name] | — | ⚠️ Missing — no ticket written |
| [Component name] | [S4] | ⚠️ Partial — error state not covered |

Missed components: [list any ⚠️ items with suggested ticket titles]
```

If no Figma was provided, skip this step and note:
"No Figma provided — component coverage check skipped."

---

## Step 6 — Refine Prompt

Always end output with:

```
---
💬 Refine: Type a ticket ID + instruction to update it.
   Examples:
   - "S3 — add error state for network failure"
   - "E1 — move X to V2"
   - "Split S2 into two stories"
   - "Add a spike for the auth approach"
   - "Generate V2 stories for Epic 1"
---
```

---

## Formatting Rules

- Output order: Epics → Stories (grouped under parent Epic) → Features → Bugs → Chores → Spikes
- Number every ticket: E1, S1, S2, F1, B1, C1, SP1 etc.
- Keep assumptions to one line max
- Priority: P0 = launch blocker, P1 = core launch, P2 = important, P3 = nice to have, P4 = future
- Effort: S = hours, M = 1–2 days, L = 3–5 days, XL = 1+ week
- Render `Type:`, `Effort:`/story points, and epic-link fields using the
  target platform's native vocabulary per `references/platform-mapping.md`.
  If the platform is unknown or "Generic," use the labels exactly as written
  in the templates above.

**Links rules:**
- Epic: PRD + Figma + Meeting (if transcript provided) + Other
- User Story / Feature / Bug / Chore / Spike: Figma + Other only (NO PRD link)
- Always include Figma link on every story — write "design needed" if missing
- If a Figma URL was shared in the session, append the component name:
  e.g. "https://figma.com/... — ParametersSection"
- Omit the "Other" line entirely if nothing applies
- Never write "Asset Link" — use the Links block

**Version scoping rules:**
- Default to MVP / V1 unless the user specifies otherwise
- Future version items go in the Epic's Versioning block only
- If user says "now do V2", generate stories for V2 only in a follow-up pass

**Error message rules:**
- Every error scenario in Gherkin must have a quoted, specific, user-friendly message
- Never leave error messages as generic placeholders
- Messages must say: what failed + why (if known) + what to do next

**Transcript rules:**
- Transcript content enriches descriptions and resolves ambiguity
- Transcript is linked on Epics only via the "Meeting" link field
- Never link transcript on individual stories

**Platform rules:**
- Author every ticket with the generic templates first
- Only at render time, swap in the target platform's native type/field names
- If the user has a connected tracker MCP tool (Jira, Asana, Linear, etc.)
  and asks to create the tickets directly rather than just draft them, use
  that tool — but always show the drafted tickets in chat first for review
  before creating anything

---

## Reference Files

- `references/ticket-examples.md` — good vs bad examples for each ticket type
- `references/persona-defaults.md` — default personas when PRD doesn't define roles
- `references/platform-mapping.md` — how generic ticket types and fields map
  onto Jira, Azure DevOps, Asana, Notion, Linear, and other trackers
