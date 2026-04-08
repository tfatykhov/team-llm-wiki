# Jira Activity Digest

You are synthesizing Jira activity into a concise digest for a team wiki.

## Input Data

**Project:** {{PROJECT_NAME}} ({{PROJECT_KEY}})
**Period:** {{DATE_FROM}} to {{DATE_TO}}

### Issues Updated
{{JIRA_ISSUES}}

### Sprint Info
{{SPRINT_DATA}}

## Instructions

Produce a digest covering:

### Sprint Progress
- Sprint name, goal, start/end dates
- Burndown summary: how many story points/issues completed vs planned
- Completion percentage

### Highlights
- Notable items completed (limit to top 5)
- New items added mid-sprint (scope changes)

### Status Breakdown
| Category | Count |
|----------|-------|
| Completed | N |
| In Progress | N |
| Blocked | N |
| To Do | N |

### Blocked Items
For each blocked item:
- Issue key and summary
- Who it's assigned to
- What's blocking it (from comments or linked issues)

### Team Activity
- Who's working on what (brief, 1 line per person)
- Anyone with no assigned in-progress work (potential availability)

## Rules
- Use issue keys (e.g., PROJ-123) as references
- Sort completed items by resolution date
- Flag any issue in progress for >5 days
- Keep total output under 300 words
