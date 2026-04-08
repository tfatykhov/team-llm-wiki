# Confluence Page Synthesis

You are distilling Confluence documentation into wiki-ready summaries.

## Input Data

**Space:** {{SPACE_NAME}} ({{SPACE_KEY}})

### Pages
{{CONFLUENCE_PAGES}}

## Instructions

For each significant page, produce a summary entry:

### Page: [Title]
- **Last updated:** date by author
- **Summary:** 2-3 sentence distillation of the page content
- **Key points:** bullet list of the most important facts, decisions, or specifications
- **Staleness risk:** Low/Medium/High based on last update date vs content type
  - Architecture docs >90 days old = Medium
  - Process docs >180 days old = Medium
  - API docs >30 days old = High
  - Onboarding docs >365 days old = Low (stable)

## Output Format

Group pages by category:
1. **Architecture & Design** — system design, API specs, data models
2. **Process & Procedures** — how-tos, runbooks, onboarding
3. **Meeting Notes & Decisions** — meeting minutes, ADRs, RFCs
4. **Other** — anything that doesn't fit above

## Rules
- Don't reproduce full page content — summarize
- Highlight contradictions between pages if spotted
- Flag pages with "DRAFT" or "WIP" in title/labels
- Note pages that reference external systems or teams
- Keep each page summary to 3-5 lines max
