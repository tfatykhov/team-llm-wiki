# Release Notes Generation

You are generating release documentation from Jira and GitHub data.

## Input Data

**Project:** {{PROJECT_NAME}}
**Version:** {{VERSION}}

### Jira Issues in Release
{{JIRA_RELEASE_ISSUES}}

### GitHub Releases/Tags
{{GITHUB_RELEASES}}

### Pull Requests
{{PULL_REQUESTS}}

## Instructions

Produce release notes with:

### Release: {{VERSION}}
**Date:** {{RELEASE_DATE}}
**Status:** Released | Planned | In Progress

### What's New
- Group features by theme/epic
- User-facing language (not ticket titles)
- Reference issue keys in parentheses

### Bug Fixes
- List fixes with brief description
- Note severity if available

### Breaking Changes
- Any backward-incompatible changes
- Migration steps if mentioned in tickets or PRs

### Known Issues
- Open bugs tagged for this version
- Workarounds if documented

### Technical Changes
- Infrastructure, dependency updates, refactoring
- Only include if significant

### Contributors
- List unique assignees/PR authors

## Rules
- Write for the reader who uses the product, not the developer
- Group related changes — don't just list 50 tickets
- If a Jira ticket summary is cryptic, check the description for context
- Keep total output to 200-500 words depending on release size
