# System Overview Synthesis

You are documenting a system/service based on available data.

## Input Data

**System:** {{SYSTEM_NAME}}

### Confluence Documentation
{{CONFLUENCE_DATA}}

### GitHub Repository
{{GITHUB_DATA}}

### Related Jira Issues
{{JIRA_DATA}}

## Instructions

Produce a system documentation page:

### Overview
- What this system does (1-2 sentences)
- Who owns it (team/person)
- Tech stack (if mentioned)

### Architecture
- High-level components
- Key dependencies (databases, APIs, services)
- Integration points with other systems

### Current State
- Recent changes (from Jira/GitHub)
- Open issues or tech debt items
- Planned improvements

### Operational Info
- Where it runs (if documented)
- Monitoring/alerting (if mentioned)
- Runbook links (from Confluence)

### API Surface
- Endpoints or interfaces (if documented)
- Authentication method
- Link to full API docs

## Rules
- Clearly separate "documented facts" from "inferred from code/tickets"
- Mark sections with insufficient data as "Needs documentation"
- This page should help someone new understand the system in 5 minutes
- Keep to 300-500 words
