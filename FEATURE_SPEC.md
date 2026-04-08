# Team LLM Wiki — Feature Specification

> Stack-agnostic specification. Implementable in any language, with any LLM provider.

---

## 1. Core Concept

A local CLI tool that polls enterprise data sources (Jira, Confluence, GitHub),
synthesizes the information using an LLM, and outputs a structured markdown wiki
that stays current with minimal user intervention.

**Input:** API data from Jira, Confluence, GitHub, Slack exports, meeting notes
**Processing:** LLM-powered synthesis with templated prompts
**Output:** Versioned markdown files with YAML frontmatter

---

## 2. Features

### F001 — Configuration Management

**Priority:** P0 (required for everything else)

The system reads a local config file defining:
- LLM provider and model selection
- Source connections (URLs, auth references)
- Projects/spaces to monitor
- Output directory location
- Sync schedule

**Requirements:**
- Config file format: YAML
- API tokens referenced by environment variable name, never stored in config
- Example config committed to repo; real config gitignored
- Validation on load with clear error messages for missing/invalid fields
- Support for multiple LLM providers via provider identifier string

### F002 — Source Connectors

**Priority:** P0

Pluggable connectors that fetch data from enterprise sources.

#### F002.1 — Jira Connector
- Authenticate via email + API token (Atlassian Cloud) or PAT (Server/DC)
- Fetch issues by project key using JQL
- Support filters: status, sprint, date range, assignee, label
- Retrieve: summary, description, status, assignee, priority, comments, transitions, linked issues
- Retrieve sprint information: active sprint, sprint goals, velocity
- Rate limit handling with backoff
- Pagination for large result sets (>50 issues)

#### F002.2 — Confluence Connector
- Authenticate via email + API token
- Fetch pages by space key
- Support CQL (Confluence Query Language) for targeted fetches
- Retrieve: title, body (convert storage format to plain text), labels, last modified, author
- Handle nested page hierarchies (parent/child relationships)
- Attachment metadata (not content)

#### F002.3 — GitHub Connector
- Authenticate via Personal Access Token
- Fetch: open PRs, recent commits, releases, issues
- Per-repository configuration
- Retrieve: PR titles/descriptions/reviews, commit messages, release notes, issue discussions

#### F002.4 — Static File Ingest
- Read local markdown/text files from a designated input directory
- Support for meeting notes, design docs, RFCs dropped as files
- Parse frontmatter if present for metadata

**Connector Interface (abstract):**
```
connect(config) → connection
fetch(connection, query_params) → raw_data[]
transform(raw_data) → normalized_record[]
```

Every connector must implement this interface. Normalized records have a common schema:
```
NormalizedRecord:
  source: string        # "jira", "confluence", "github"
  source_id: string     # unique ID in source system
  title: string
  body: string          # main text content
  metadata: map         # source-specific fields
  url: string           # link back to source
  updated_at: timestamp
  fetched_at: timestamp
```

### F003 — Caching Layer

**Priority:** P1

Cache raw API responses locally to enable:
- Incremental syncs (only re-fetch changed data)
- Offline re-synthesis (change prompts without re-fetching)
- Debugging (inspect what the LLM received)

**Requirements:**
- Store raw API responses as JSON files
- Directory structure: `.cache/{source}/{project-or-space}/{timestamp}.json`
- Track last-fetch timestamps per source+project
- Cache invalidation: by age (configurable TTL) or manual purge
- Gitignored by default
- Deduplication: don't re-cache identical responses

### F004 — LLM Synthesis Engine

**Priority:** P0

The core intelligence layer. Takes cached source data + prompt templates and produces wiki pages.

**Requirements:**
- Provider-agnostic interface:
  ```
  synthesize(prompt: string, context: string, config: LLMConfig) → string
  ```
- Support providers: Anthropic (Claude), OpenAI (GPT), Ollama (local), any OpenAI-compatible API
- Prompt templates loaded from `prompts/` directory as markdown files
- Template variables substituted at runtime (e.g., `{{PROJECT_NAME}}`, `{{JIRA_DATA}}`)
- Token budget management: truncate context if it exceeds model limits
- Retry with exponential backoff on transient failures
- Cost tracking: log tokens used per synthesis call
- Dry-run mode: show prompt + context without calling LLM

### F005 — Wiki Page Generation

**Priority:** P0

Transform LLM synthesis output into structured markdown files.

**Requirements:**
- Every page includes YAML frontmatter:
  ```yaml
  ---
  title: "Project Alpha Status"
  generated: 2026-04-08T05:00:00Z
  sources:
    - type: jira
      project: ALPHA
      issues_count: 47
    - type: confluence
      space: ENG
      pages: ["Architecture Overview", "API Design"]
  previous_hash: abc123  # content hash of previous version
  ---
  ```
- Page types with distinct templates:
  - **Project overview** — goals, team, current status, risks, links
  - **Sprint/iteration status** — what's in progress, blocked, completed
  - **Release notes** — changes, features, fixes, known issues
  - **System documentation** — architecture, dependencies, APIs
  - **Decision log** — decisions made, context, alternatives considered
- Diff-aware: only overwrite if content actually changed (compare hashes)
- Preserve any manually-added sections marked with `<!-- manual -->` tags
- Output directory is configurable

### F006 — CLI Interface

**Priority:** P0

Command-line interface for all operations.

**Commands:**

| Command | Description |
|---------|-------------|
| `wiki init` | Create config from template, set up directory structure |
| `wiki sync` | Full sync: fetch all sources → synthesize → write pages |
| `wiki sync --source <name>` | Sync one source only |
| `wiki sync --project <key>` | Sync one project only |
| `wiki sync --dry-run` | Show what would change without writing |
| `wiki sources` | List configured sources and connection status |
| `wiki rebuild <path>` | Force re-synthesis of specific page |
| `wiki ask "<question>"` | Query the wiki using LLM (stretch goal) |
| `wiki cache clear` | Purge cached API responses |
| `wiki cost` | Show LLM token usage and estimated cost |

**Flags (global):**
- `--config <path>` — custom config file location
- `--verbose` — detailed logging
- `--quiet` — errors only

### F007 — Git Integration

**Priority:** P1

Auto-commit wiki changes for version history.

**Requirements:**
- After each sync, if files changed:
  - `git add` changed files in wiki directory
  - `git commit` with descriptive message listing what was updated
  - Commit message format: `[wiki-sync] Update {project} status ({N} sources refreshed)`
- Optional: auto-push to remote (configurable, off by default)
- Don't commit cache directory
- Don't commit config with secrets

### F008 — Scheduling

**Priority:** P2

Run syncs on a schedule without external tools.

**Requirements:**
- Simple interval-based scheduling (every N minutes)
- Run as foreground process: `wiki watch`
- Log each sync cycle with timestamp and summary
- Graceful shutdown on SIGINT/SIGTERM
- Alternative: document cron/Task Scheduler setup for users who prefer OS-level scheduling

### F009 — Drift Detection

**Priority:** P2 (enhancement)

Detect when documentation diverges from reality.

**Requirements:**
- Compare Confluence documentation against Jira activity
- Flag pages not updated in >30 days when related Jira project is active
- Flag discrepancies: e.g., Confluence says "API v2" but recent Jira tickets reference "API v3"
- Output drift report as a wiki page: `wiki/status/drift-report.md`
- Configurable staleness thresholds

### F010 — Cross-Project Dependency Map

**Priority:** P3 (enhancement)

Auto-detect relationships between projects.

**Requirements:**
- Parse Jira issue links (blocks, is-blocked-by, relates-to) across projects
- Identify shared components mentioned in multiple projects
- Generate a dependency summary page: `wiki/status/dependencies.md`
- Format as text-based dependency list (no graphical rendering required)

### F011 — Ask the Wiki

**Priority:** P3 (stretch goal)

Natural language queries against compiled wiki content.

**Requirements:**
- Read all wiki pages into context
- User asks a question via CLI
- LLM answers using wiki content as context
- Cite sources (which wiki pages and original source links)
- Handle "I don't know" gracefully when wiki doesn't cover the topic

---

## 3. Data Flow

```
┌─────────────────────────────────────────────────────────────┐
│                        wiki sync                            │
│                                                             │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐               │
│  │   Jira   │   │Confluence│   │  GitHub   │  ... sources  │
│  └────┬─────┘   └────┬─────┘   └────┬─────┘               │
│       │              │              │                       │
│       ▼              ▼              ▼                       │
│  ┌──────────────────────────────────────┐                   │
│  │         Connector Layer              │                   │
│  │   fetch → normalize → cache         │                   │
│  └──────────────┬───────────────────────┘                   │
│                 │                                           │
│                 ▼                                           │
│  ┌──────────────────────────────────────┐                   │
│  │        Synthesis Engine              │                   │
│  │   load prompt template              │                   │
│  │   inject cached data as context     │                   │
│  │   call LLM provider                 │                   │
│  │   parse response                    │                   │
│  └──────────────┬───────────────────────┘                   │
│                 │                                           │
│                 ▼                                           │
│  ┌──────────────────────────────────────┐                   │
│  │        Wiki Writer                   │                   │
│  │   add frontmatter                   │                   │
│  │   diff against existing page        │                   │
│  │   write if changed                  │                   │
│  └──────────────┬───────────────────────┘                   │
│                 │                                           │
│                 ▼                                           │
│  ┌──────────────────────────────────────┐                   │
│  │        Git Integration               │                   │
│  │   stage changed files               │                   │
│  │   commit with summary               │                   │
│  └──────────────────────────────────────┘                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Non-Functional Requirements

- **Startup time:** < 2 seconds for CLI commands
- **Sync time:** < 5 minutes for 10 projects with 500 total issues
- **LLM cost:** Track and display per-sync; user sets budget cap
- **Offline:** Synthesis works from cache without source connectivity
- **Platform:** Windows, macOS, Linux
- **Dependencies:** Minimal — standard HTTP client, YAML parser, LLM SDK
- **Security:** No secrets in code/config files; env vars only; no telemetry

---

## 5. Out of Scope (v1)

- Web UI or server
- Multi-user access control
- Real-time webhooks from sources
- Embedding/vector search
- Database storage
- Docker/containerization
- CI/CD integration
- Slack bot or chat interface
