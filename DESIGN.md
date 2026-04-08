# Team LLM Wiki — Design Document

**Version:** 0.1.0-draft
**Date:** 2026-04-08
**Author:** Tim Fatykhov / Nous
**Repository:** https://github.com/tfatykhov/team-llm-wiki

---

## 1. Vision

Most enterprise teams drown in fragmented knowledge — Confluence pages go stale, Jira tickets tell half-stories, Slack threads vanish, meeting notes live in someone's Google Doc. Nobody maintains the cross-references. Nobody keeps the big picture current. The maintenance burden grows faster than the value, so people stop trying.

**Team LLM Wiki** solves this by applying the [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (Andrej Karpathy, 2026) to enterprise team environments. An LLM agent continuously ingests information from team sources — Confluence spaces, Jira projects, Git repositories, meeting transcripts, Slack channels — and compiles it into a **persistent, interlinked, always-current wiki** of markdown files.

The wiki is the **single pane of glass** for everything a team is working on: project status, architecture decisions, release history, team knowledge, open questions, and cross-project dependencies.

The LLM does the grunt work. Humans curate, direct, and think.

---

## 2. Core Principles

1. **Compiled knowledge, not retrieval** — Unlike RAG, the wiki synthesizes information once and keeps it current. Cross-references are pre-built. Contradictions are pre-flagged.
2. **Sources are immutable** — Raw ingested data is never modified. The wiki layer is the LLM's workspace.
3. **Team-first** — Multiple team members can query, direct, and contribute. The wiki is a shared artifact.
4. **Enterprise-native** — First-class integration with Confluence, Jira, and the tools teams already use.
5. **Git-native** — The wiki is a Git repo. Version history, branching, PRs, and collaboration come free.
6. **Transparent provenance** — Every wiki page traces back to its sources. Every claim is citable.

---

## 3. Architecture

### 3.1 Three-Layer Model (adapted from Karpathy)

```
┌─────────────────────────────────────────────────────┐
│                    SCHEMA LAYER                      │
│  AGENTS.md / CLAUDE.md — conventions, workflows,     │
│  page templates, domain glossary, team config        │
└────────────────────────┬────────────────────────────┘
                         │ governs
┌────────────────────────▼────────────────────────────┐
│                    WIKI LAYER                        │
│  LLM-generated markdown: project pages, entity      │
│  pages, status dashboards, release notes, ADRs,     │
│  comparisons, syntheses, index, log                  │
└────────────────────────┬────────────────────────────┘
                         │ derived from
┌────────────────────────▼────────────────────────────┐
│                  RAW SOURCES LAYER                   │
│  Confluence pages, Jira issues, Git commits,         │
│  meeting transcripts, Slack threads, documents,      │
│  manual drops                                        │
└─────────────────────────────────────────────────────┘
```

### 3.2 Enterprise Source Connectors

- **Confluence** — REST API (v2), space-level watch, webhook on page update. Extracts: page content, page tree hierarchy, labels, comments, attachments metadata.
- **Jira** — REST API + JQL polling / webhooks. Extracts: issues, epics, sprints, status transitions, comments, links, fix versions, custom fields.
- **GitHub/GitLab** — Webhooks + API. Extracts: PRs, commits (messages + diffs summary), releases, README changes, CI status.
- **Slack** — Bolt SDK / Events API. Extracts: channel messages (configurable channels), thread summaries, shared files.
- **Meeting transcripts** — File drop (manual or automated from Otter.ai / Fireflies / Teams). Extracts: speakers, action items, decisions, topics.
- **Manual sources** — File drop into `raw/` directory. Articles, PDFs, docs, images.

Each connector produces a **source manifest** — a JSON sidecar recording origin URL, fetch timestamp, content hash, and connector version. This enables incremental sync and deduplication.

### 3.3 System Components

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Connector  │────▶│   Ingestion  │────▶│   Wiki       │
│   Layer      │     │   Pipeline   │     │   Engine     │
│              │     │              │     │              │
│ • Confluence │     │ • Normalize  │     │ • Create/    │
│ • Jira       │     │ • Deduplicate│     │   Update     │
│ • GitHub     │     │ • Chunk if   │     │   pages      │
│ • Slack      │     │   needed     │     │ • Cross-ref  │
│ • Manual     │     │ • Queue for  │     │ • Index      │
│              │     │   LLM        │     │ • Log        │
└──────────────┘     └──────────────┘     └──────────────┘
                                                │
                     ┌──────────────┐           │
                     │   Query      │◀──────────┘
                     │   Interface  │
                     │              │
                     │ • CLI        │
                     │ • Slack bot  │
                     │ • Web UI     │
                     └──────────────┘
```

---

## 4. Wiki Structure

### 4.1 Directory Layout

```
team-llm-wiki/
├── AGENTS.md                    # Schema: LLM instructions, conventions
├── config/
│   ├── connectors.yaml          # Connector configs (Confluence spaces, Jira projects, etc.)
│   ├── team.yaml                # Team members, roles, notification prefs
│   └── wiki-schema.yaml         # Page types, required frontmatter, templates
├── raw/                         # Immutable source layer
│   ├── confluence/              # Cached Confluence pages (markdown + manifest)
│   ├── jira/                    # Jira issue snapshots
│   ├── github/                  # PR summaries, release notes
│   ├── slack/                   # Thread digests
│   ├── meetings/                # Transcripts
│   └── manual/                  # Manually added sources
├── wiki/                        # LLM-generated wiki layer
│   ├── index.md                 # Master index of all pages
│   ├── log.md                   # Chronological activity log
│   ├── projects/                # One page per project
│   │   ├── project-alpha.md
│   │   └── project-beta.md
│   ├── teams/                   # Team and people pages
│   ├── systems/                 # Architecture, services, infrastructure
│   ├── releases/                # Release notes, version history
│   ├── decisions/               # ADRs and key decisions
│   ├── concepts/                # Domain concepts, glossary entries
│   ├── status/                  # Auto-generated status dashboards
│   │   ├── weekly-digest.md     # Weekly rollup
│   │   └── sprint-current.md   # Current sprint status
│   ├── queries/                 # Saved query results filed back
│   └── meta/                    # Wiki health, lint reports
│       ├── contradictions.md
│       ├── gaps.md
│       └── orphans.md
└── tools/                       # CLI utilities
    ├── search.py                # Local wiki search
    ├── ingest.py                # Source ingestion driver
    ├── lint.py                  # Wiki health checker
    └── sync.py                  # Connector sync orchestrator
```

### 4.2 Page Frontmatter Standard

Every wiki page includes YAML frontmatter for machine-readability:

```yaml
---
title: "Project Alpha"
type: project                          # project | team | system | release | decision | concept | status | query
created: 2026-04-08
updated: 2026-04-08
sources:                               # Provenance chain
  - confluence://TEAM/Project+Alpha+Overview
  - jira://ALPHA (epic: ALPHA-100)
  - github://tfatykhov/project-alpha (releases)
tags: [payments, microservices, q2-2026]
status: active                         # active | completed | archived | draft
owner: jane.doe                        # Primary team owner
related:                               # Cross-references
  - "[[project-beta]]"
  - "[[payments-service]]"
confidence: high                       # high | medium | low — how current/reliable
---
```

### 4.3 Enterprise Page Types

**Project Pages** — The core artifact. One page per active project/initiative containing:
- Summary and goals
- Current status (auto-updated from Jira sprint data)
- Key decisions made (linked to decision pages)
- Architecture overview (linked to system pages)
- Release history (linked to release pages)
- Open questions and risks
- Team members and roles
- Links to raw sources (Confluence pages, Jira epics)

**Status Dashboards** — Auto-generated rollups:
- `sprint-current.md` — synthesized from Jira sprint board, updated on every sync
- `weekly-digest.md` — auto-generated weekly, summarizing all changes across all projects
- `team-bandwidth.md` — who's working on what, based on Jira assignments

**Release Pages** — Per-release documentation:
- What shipped, linked Jira issues, GitHub PRs
- Breaking changes, migration notes
- Rollback procedures
- Post-release observations

**Decision Pages (ADR-style)** — Key technical or process decisions:
- Context, options considered, decision made, consequences
- Auto-extracted from Confluence ADR pages or meeting transcripts
- Cross-linked to affected projects and systems

---

## 5. Operations

### 5.1 Ingest Flow

```
Source event (webhook / poll / manual drop)
    │
    ▼
Connector fetches content → writes to raw/ with manifest
    │
    ▼
Ingestion pipeline normalizes to markdown
    │
    ▼
LLM reads source + reads index.md to find related pages
    │
    ▼
LLM creates/updates wiki pages:
  • Source summary page
  • Updates to project/entity/concept pages
  • New cross-references
  • Index.md update
  • Log.md append
    │
    ▼
Git commit with structured message:
  "ingest: [source-type] Title — N pages touched"
```

**Confluence-specific ingest:**
- Monitor configured spaces via REST API polling (or webhook if available)
- On page create/update: fetch page content, convert to markdown, diff against previous snapshot
- LLM processes the **diff** for updates (not full re-read) to stay efficient
- Preserve Confluence page hierarchy as metadata for wiki cross-referencing

**Jira-specific ingest:**
- Poll via JQL on schedule (e.g., `project in (ALPHA, BETA) AND updated >= -1h`)
- Track status transitions — these are the most valuable signals for project status pages
- Extract sprint data for status dashboard generation
- Link issues to wiki project pages via epic/label mapping

### 5.2 Query Flow

Team members ask questions via CLI, Slack bot, or web UI:

```
"What's the current status of Project Alpha?"
"What decisions have we made about the payments architecture?"
"What shipped in the last two weeks across all projects?"
"Are there any contradictions between the Alpha and Beta API specs?"
```

The LLM:
1. Reads `index.md` to find relevant pages
2. Reads those pages
3. Synthesizes an answer with `[[wiki-page]]` citations
4. Optionally files the answer as a new wiki page (e.g., a comparison or analysis)

### 5.3 Lint / Health Check

Periodic automated sweep (daily or weekly):

- **Stale check** — pages not updated in N days whose sources have changed
- **Contradiction scan** — claims in one page that conflict with another
- **Orphan detection** — pages with no inbound links
- **Gap analysis** — entities mentioned frequently but lacking their own page
- **Source coverage** — Confluence pages or Jira epics with no corresponding wiki page
- **Status freshness** — project status pages older than the latest Jira transitions

Results written to `wiki/meta/` and optionally pushed as Slack notifications.

### 5.4 Scheduled Operations

- **Jira sync** — Every 30 min — Poll for issue updates, refresh sprint status
- **Confluence sync** — Every 1 hour — Poll for page updates in watched spaces
- **GitHub sync** — Webhook-driven — PR merges, releases
- **Sprint status rebuild** — Daily 9am — Regenerate sprint-current.md
- **Weekly digest** — Monday 8am — Generate weekly-digest.md from log
- **Full lint** — Sunday midnight — Comprehensive wiki health check
- **Stale page check** — Daily — Flag pages that may need refresh

---

## 6. Team Collaboration Model

### 6.1 Shared Access

The wiki is a **Git repository** that all team members can:
- **Browse** — via GitHub, Obsidian (synced), or web UI
- **Query** — via Slack bot or CLI
- **Direct** — tell the LLM to focus on specific topics, re-analyze something, or restructure pages
- **Contribute** — drop sources into `raw/manual/` or trigger ingests

### 6.2 Multi-User Interaction

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Alice   │  │   Bob    │  │  Carol   │
│ (Slack)  │  │  (CLI)   │  │ (Web UI) │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │             │              │
     └─────────────┼──────────────┘
                   │
           ┌───────▼───────┐
           │  Query Router │
           │  (identifies  │
           │   user context│
           │   + wiki)     │
           └───────┬───────┘
                   │
           ┌───────▼───────┐
           │   LLM Agent   │
           │  (reads wiki, │
           │   generates   │
           │   response)   │
           └───────┬───────┘
                   │
           ┌───────▼───────┐
           │   Git commit  │
           │  (if wiki     │
           │   was updated)│
           └───────────────┘
```

### 6.3 Access Control

- Wiki content inherits access from the Git repo (GitHub permissions)
- Connector credentials stored in environment variables or secrets manager, never in repo
- Optional: page-level visibility tags in frontmatter (`visibility: team | leads | public`)
- Audit trail via Git history — who triggered what ingest, which LLM made which edit

### 6.4 Review Workflow (Optional)

For teams that want human review before wiki updates:
- LLM creates updates on a branch
- Opens a PR with summary of changes
- Team member reviews and merges
- Configurable per page-type (e.g., auto-merge status pages, require review for ADRs)

---

## 7. Enterprise Integration Details

### 7.1 Confluence Connector

```yaml
# config/connectors.yaml (Confluence section)
confluence:
  base_url: https://yourcompany.atlassian.net/wiki
  auth: api_token          # via env: CONFLUENCE_USER + CONFLUENCE_TOKEN
  spaces:
    - key: TEAM
      label_filter: []     # ingest all pages
      sync_comments: true
    - key: ARCH
      label_filter: [adr, architecture]
      sync_comments: false
  poll_interval_minutes: 60
  page_tree_depth: 3       # follow child pages N levels deep
  convert_to_markdown: true # use Confluence storage format → markdown
```

**What Confluence gives us:**
- Long-form documentation, design docs, runbooks
- Architecture Decision Records
- Meeting notes (if stored there)
- Onboarding guides, process docs
- Page hierarchy = implicit topic structure

### 7.2 Jira Connector

```yaml
# config/connectors.yaml (Jira section)
jira:
  base_url: https://yourcompany.atlassian.net
  auth: api_token          # via env: JIRA_USER + JIRA_TOKEN
  projects:
    - key: ALPHA
      issue_types: [Epic, Story, Bug, Task]
      fields: [summary, status, assignee, priority, labels, fixVersions, sprint, description, comment]
    - key: BETA
      issue_types: [Epic, Story, Bug]
  jql_extra: "status changed AFTER -1h"  # incremental sync
  poll_interval_minutes: 30
  track_transitions: true   # record status change history
  sprint_boards:
    - board_id: 42
      name: "Alpha Sprint Board"
```

**What Jira gives us:**
- Real-time project status (what's in progress, blocked, done)
- Sprint velocity and burndown signals
- Release scope (fixVersion mapping)
- Who's working on what
- Bug trends, tech debt indicators
- Epic-level progress for project pages

### 7.3 Cross-Source Synthesis (the real value)

The magic happens when the LLM connects information across sources:

- A Jira epic `ALPHA-100` is linked to Confluence design doc `TEAM/Alpha API Design` → the wiki project page references both, noting the design doc's decisions and the epic's implementation status
- A GitHub PR merges with message "fixes ALPHA-250" → the wiki updates the project page's release section AND the relevant system architecture page
- A meeting transcript mentions "we decided to switch Alpha to event-driven" → the wiki creates a decision page, updates the architecture page, and flags potential contradictions with the existing sync-based design doc in Confluence
- Jira sprint board shows ALPHA-300 blocked → wiki status page notes the blocker and cross-references the blocking issue's context

---

## 8. Technology Stack (Proposed)

### 8.1 Core

- **Language:** Python 3.11+
- **LLM:** Claude (Anthropic API) — primary; OpenAI as fallback
- **Wiki format:** Markdown files in Git
- **Storage:** Local filesystem + Git (GitHub for remote)
- **Search:** `qmd` (hybrid BM25/vector) for wiki search at scale; `index.md` for small wikis

### 8.2 Connectors

- **Confluence:** `atlassian-python-api` or direct REST v2
- **Jira:** `jira` Python library or direct REST
- **GitHub:** `PyGithub` or GitHub REST API
- **Slack:** `slack-bolt` for bot + events

### 8.3 Interface Options

- **CLI** — primary interface for power users; `click`-based
- **Slack bot** — for team-wide query access; responds in threads
- **Web UI** — lightweight read-only dashboard; FastAPI + HTMX or similar
- **Obsidian** — for local browsing (team members clone the repo, open in Obsidian)

### 8.4 Infrastructure

- **Scheduling:** `cron` or `APScheduler` for sync jobs
- **Queue:** Simple file-based queue or Redis for multi-worker setups
- **Secrets:** Environment variables (dev), AWS Secrets Manager / Vault (prod)
- **Deployment:** Single server (MVP), containerized (scaling)

---

## 9. Implementation Roadmap

### Phase 1: Foundation (Weeks 1–2)
- [ ] Repository structure and AGENTS.md schema
- [ ] Manual source ingestion (drop markdown files, LLM processes them)
- [ ] Wiki page generation with frontmatter, cross-references, index, log
- [ ] CLI for ingest, query, and lint operations
- [ ] Basic search over wiki pages

### Phase 2: Confluence + Jira Integration (Weeks 3–4)
- [ ] Confluence connector — space polling, page fetch, markdown conversion
- [ ] Jira connector — JQL polling, issue fetch, transition tracking
- [ ] Incremental sync with change detection (content hashing)
- [ ] Auto-generation of project status pages from Jira sprint data
- [ ] Cross-source linking (Confluence page ↔ Jira epic ↔ wiki page)

### Phase 3: Team Features (Weeks 5–6)
- [ ] Slack bot for team queries
- [ ] Scheduled syncs and automated status page generation
- [ ] Weekly digest generation
- [ ] PR-based review workflow for wiki updates
- [ ] Team configuration (members, roles, notification preferences)

### Phase 4: Polish + Scale (Weeks 7–8)
- [ ] GitHub/GitLab connector
- [ ] Meeting transcript ingestion
- [ ] Full lint suite with Slack notifications
- [ ] Web UI dashboard
- [ ] `qmd` integration for scaled search
- [ ] Performance optimization for large wikis (100+ sources)

### Phase 5: Advanced (Future)
- [ ] Slack channel monitoring (conversation → wiki)
- [ ] Auto-generated onboarding guides for new team members
- [ ] Anomaly detection (project risk signals from Jira patterns)
- [ ] Multi-team support (multiple wiki instances, shared concepts layer)
- [ ] RAG fallback for queries that need raw source access beyond wiki
- [ ] Confluence write-back (optional: push status pages back to Confluence)

---

## 10. Differentiating Ideas

### 10.1 "Living Project Pages"
Project pages aren't static docs — they update themselves. Every Jira transition, every Confluence edit, every merged PR refines the project's wiki page. A manager can open `wiki/projects/alpha.md` on Monday morning and see a current, synthesized view without asking anyone.

### 10.2 "Ask the Wiki" Slack Bot
Team members type `/wiki what's blocking the Alpha release?` in Slack. The bot queries the wiki, synthesizes an answer from project status, recent Jira blockers, and the latest sprint board, and responds in-thread with citations to wiki pages.

### 10.3 "Institutional Memory"
When someone new joins the team, the wiki is their onboarding doc. It contains not just what the projects are, but why decisions were made, what was tried before, what the open questions are. The wiki captures the context that normally lives only in people's heads.

### 10.4 "Cross-Project Dependency Map"
The LLM identifies dependencies between projects by analyzing Jira links, Confluence references, and code dependencies. The wiki maintains a dependency graph page showing how projects interconnect, flagging risks when a dependency is blocked or delayed.

### 10.5 "Drift Detection"
Compare Confluence documentation against actual implementation (from Jira tickets and GitHub). Flag when documentation says one thing but the team built something different. This catches the #1 enterprise documentation problem: docs that were accurate once but drifted.

### 10.6 "Release Readiness Scorecard"
Before a release, auto-generate a readiness page: test coverage signals, open bugs by severity, doc completeness, runbook status, rollback plan existence. Synthesized from Jira, GitHub, and Confluence.

### 10.7 "Meeting → Action → Tracking"
Ingest a meeting transcript → extract action items → create/link Jira issues → track completion on the project page. Close the loop between "we said we'd do X" and "X got done."

### 10.8 "Competitive/Landscape Wiki" (Stretch)
Same pattern applied to external intelligence — competitor announcements, market reports, analyst notes. Maintain an evolving competitive landscape wiki alongside the internal project wiki.

---

## 11. Key Design Decisions

### Why Markdown + Git (not a database)?
- Zero infrastructure to start
- Every team member already has Git
- Full version history for free
- Works with Obsidian, VS Code, GitHub's web UI, any text editor
- Branching enables experimental wiki restructuring
- Easy to back up, migrate, or fork

### Why LLM-generated (not human-written with LLM assist)?
- The bottleneck is maintenance, not creation. LLMs excel at the cross-referencing, updating, and bookkeeping that humans abandon.
- Humans curate sources and direct analysis. The LLM handles everything else.
- If a page is wrong, you tell the LLM to fix it — or you edit it directly and the LLM respects your changes on next pass.

### Why not just improve our existing Confluence?
- Confluence is a great source but a poor synthesis layer. It's page-per-page with weak cross-referencing.
- The wiki layer sits **on top of** Confluence, not instead of it. Teams keep using Confluence as they always have. The wiki watches and synthesizes.
- The wiki can actually drive Confluence improvements by flagging stale or contradictory Confluence pages.

---

## 12. Security & Compliance Considerations

- **Credentials:** All API tokens stored in environment variables or secrets manager. Never committed to repo.
- **Data classification:** Frontmatter `visibility` field supports access tiers. Git branch protection can enforce review for sensitive pages.
- **Audit trail:** Full Git history of every wiki change. Log.md provides human-readable timeline.
- **Data residency:** LLM API calls send content to the LLM provider. For sensitive environments, consider self-hosted models or confirm provider's data handling policies.
- **Retention:** Raw sources can be pruned on schedule. Wiki pages persist as long as they're relevant. Archival workflow for completed projects.

---

## 13. Success Metrics

- **Adoption:** Number of team members querying the wiki weekly
- **Freshness:** Average age of project status pages (target: < 24 hours stale)
- **Coverage:** % of active projects with wiki pages; % of Confluence spaces monitored
- **Query satisfaction:** Do wiki answers resolve questions without follow-up?
- **Maintenance cost:** Time humans spend curating vs. time saved not searching
- **Drift reduction:** Number of documentation inconsistencies caught and resolved

---

## 14. Open Questions

1. **LLM cost management** — How to budget API calls for a team wiki with frequent syncs? Batching? Cheaper models for routine updates, stronger models for synthesis?
2. **Conflict resolution** — When the LLM's wiki update contradicts a human's manual edit, who wins?
3. **Scale limits** — At what point does index.md-based navigation break down? When to introduce vector search?
4. **Confluence write-back** — Should the wiki push synthesized content back to Confluence, or stay read-only?
5. **Multi-LLM** — Can different connectors use different models (e.g., fast model for Jira polling, strong model for synthesis)?

---

## References

- [Andrej Karpathy — LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — The original pattern
- [Vannevar Bush — "As We May Think" (1945)](https://www.theatlantic.com/magazine/archive/1945/07/as-we-may-think/303881/) — The Memex vision
- [Marvin Minsky — Society of Mind](https://en.wikipedia.org/wiki/Society_of_Mind) — Distributed cognitive architecture
