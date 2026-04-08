# Decision Log Extraction

You are extracting architectural and process decisions from team communications.

## Input Data

**Source Period:** {{DATE_FROM}} to {{DATE_TO}}

### Confluence ADRs/RFCs
{{CONFLUENCE_DECISIONS}}

### Jira Discussions (from comments)
{{JIRA_DISCUSSIONS}}

### Meeting Notes
{{MEETING_NOTES}}

## Instructions

Extract decisions into a structured log:

For each decision found:

### DEC-{{NUMBER}}: [Decision Title]
- **Date:** when the decision was made or discussed
- **Status:** Decided | Proposed | Superseded
- **Context:** What problem or question prompted this (1-2 sentences)
- **Decision:** What was decided (1-2 sentences)
- **Alternatives considered:** What else was discussed (bullet list)
- **Consequences:** Known trade-offs or follow-up actions
- **Source:** Link to original Confluence page, Jira ticket, or meeting notes

## Rules
- A "decision" is a choice between alternatives that affects the project
- Don't log routine task assignments as decisions
- If a decision was later reversed, mark the original as "Superseded" and link to the new one
- Look for decision language: "we decided", "agreed to", "going with", "chose", "approved"
- Order by date, newest first
