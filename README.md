# pm-claude-skills

Reusable Claude Skills for product managers — built from real PM work, not theory.

These skills help a PM turn messy product inputs into ready-to-use work, faster and more consistently. Each skill is a folder with a `SKILL.md` file that tells Claude exactly what to do, when to use it, and what good output looks like.

No real company data is used anywhere in this repo. All examples are fictional.

## What's in here

| Skill | What it does | Best for |
|---|---|---|
| [`prd-to-tickets/`](./prd-to-tickets) | Turns a PRD, Figma design, and/or meeting transcript into ready-to-use Epics, User Stories, Features, Bugs, Chores, and Spikes | PMs who write tickets from PRDs every week |

More skills will be added here as they are cleaned up for sharing.

## Skill 1: prd-to-tickets

**Input:** A PRD (PDF, Word, or pasted text), a Figma link, and/or a meeting transcript — any combination.

**Output:** Structured tickets ready to paste into your tracker, plus a short critique, a design gap analysis, and a component coverage check.

**What makes it different:**

- **FAST mode, no Q&A gate.** It critiques inline and generates tickets immediately. Assumptions are made boldly and flagged on each ticket, so you can override them.
- **Version-aware.** It only writes stories for MVP / V1 by default. V2+ scope is noted in the Epic, not turned into stories unless you ask.
- **Figma-driven.** Every screen, component, and UI state (empty, loading, error, success, disabled) becomes a story or an acceptance criterion.
- **Specific error messages.** Every error scenario gets a real, user-friendly message — what went wrong, why, and what to do next. Never "Something went wrong."
- **Works with your tracker.** It writes in a generic model first, then renders in the vocabulary of Jira, Azure DevOps, Asana, Notion, Linear, Trello, ClickUp, monday.com, or plain Markdown. See [`prd-to-tickets/references/platform-mapping.md`](./prd-to-tickets/references/platform-mapping.md).

**Ticket types it writes:** Epic, Feature, User Story, Bug, Chore, Spike — with Gherkin scenarios and acceptance criteria.

### Example

**You say:**

> Use prd-to-tickets on this PRD. These tickets are for Jira.

**You get:**

- A FAST critique (Product / Dev / QA, max 3 bullets each)
- A Figma component inventory and design gap analysis, if Figma was provided
- Epics, then stories grouped under their parent Epic, then Features, Bugs, Chores, and Spikes
- A coverage check showing every Figma component was addressed
- A refine prompt, so you can say e.g. `S3 — add error state for network failure`

See [`prd-to-tickets/references/ticket-examples.md`](./prd-to-tickets/references/ticket-examples.md) for good vs. bad examples of each ticket type.

## How to install

You need Claude Code, or any Claude setup that supports Skills.

### Option A — Claude Code (recommended)

1. Copy a skill folder into your Claude skills folder:

   ```bash
   cp -r prd-to-tickets ~/.claude/skills/
   ```

2. Restart Claude Code if it was already open.
3. Describe your task, for example:

   > Use prd-to-tickets on this PRD and generate Jira tickets.

Claude will follow the steps in `SKILL.md` and produce tickets in the format shown in `references/ticket-examples.md`.

### Option B — Claude.ai / other Claude apps

1. Open the `SKILL.md` file for the skill you want.
2. Copy its contents, or upload the file, and tell Claude:

   > Follow this skill and turn the attached PRD into tickets for Jira.

## Repo structure

```text
pm-claude-skills/
├── README.md
└── prd-to-tickets/
    ├── SKILL.md                  # The skill: name, description, workflow, ticket templates
    └── references/
        ├── persona-defaults.md   # Default personas when a PRD doesn't define roles
        ├── platform-mapping.md   # How ticket types and fields map to Jira, ADO, Asana, etc.
        └── ticket-examples.md    # Good vs. bad examples for each ticket type
```

## How this was built

These skills come from a real AI PM workflow:

- Market and competitor discovery with AI deep-research and web search
- A RAG system over end-user, prospect, and customer-call content to surface pain points and turn them into roadmap items
- Product design in Cursor, without a product designer
- Product docs, epics, and stories written with Claude and Claude Skills, plus release notes and support docs for new features

## Contributing

Found a gap, a bad example, or a platform mapping that is wrong? Open an issue or a pull request — a short before/after example helps most.

## License

MIT — free to use, copy, and adapt. See [LICENSE](./LICENSE) if added.

## About

Built by **Sarah Hashemi**, AI Product Manager in Toronto.

- Founder of Wink, a social fashion marketplace — built and led a 10-person team, scaled to 300K listed items, 45K purchases, and over $500K in revenue
- AI Product Manager, Peekage — AI/OCR fraud-review tools
- Product Manager, Nakisa and Sheypoor
