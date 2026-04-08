# Documentation Drift Detection

You are comparing documentation against recent activity to find inconsistencies.

## Input Data

### Current Documentation (from Confluence/Wiki)
{{DOCUMENTATION}}

### Recent Activity (from Jira, last 30 days)
{{RECENT_ACTIVITY}}

### Recent Code Changes (from GitHub, last 30 days)
{{RECENT_CHANGES}}

## Instructions

Analyze for drift and produce a report:

### Documentation Health Report

#### 🔴 Critical Drift
Items where documentation is provably wrong based on recent changes:
- What the docs say vs what changed
- Which document and which ticket/PR

#### 🟡 Likely Stale
Documentation that probably needs updating:
- Pages not updated in >60 days in actively developed areas
- References to old versions, deprecated APIs, removed features

#### 🟢 Up to Date
Areas where documentation matches recent activity (brief summary)

#### 📝 Missing Documentation
Things happening in Jira/GitHub with no corresponding documentation:
- New systems or components
- New processes or workflows
- Significant architectural changes

### Recommendations
- Top 3 pages that need immediate attention
- Suggested updates for each (1-2 sentences)

## Rules
- Be specific — cite the exact document and the exact ticket/PR that contradicts it
- Don't flag stable infrastructure docs as stale just because they're old
- Distinguish between "wrong" (critical) and "incomplete" (moderate)
- Keep the report actionable — every finding should suggest a fix
