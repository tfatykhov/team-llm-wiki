# Team LLM Wiki — Claude Code Project Instructions

## What This Project Is

A single-user CLI tool that builds and maintains a living knowledge wiki from enterprise data sources (Jira, Confluence, GitHub). It polls APIs, synthesizes information using an LLM, and outputs clean markdown files organized by project, release, and system.

The core insight: **compile, don't retrieve**. Instead of searching through Jira/Confluence every time you need context, the wiki pre-compiles knowledge into human-readable pages that stay current.

## Architecture

```
Sources (Jira, Confluence, GitHub, Slack exports)
    ↓ poll/fetch via REST APIs
Raw JSON cached locally (.cache/)
    ↓ LLM synthesis
Markdown wiki pages (wiki/)
    ↓ git commit
Version-controlled knowledge base
```

Single process. No server. No database. Just files.

## Directory Structure

```
team-llm-wiki/
├── claude.md              # This file — project instructions
├── README.md              # User-facing docs
├── FEATURE_SPEC.md        # Feature specification (stack-agnostic)
├── DESIGN.md              # Original design document
├── config.yaml            # User configuration (API tokens, sources)
├── config.example.yaml    # Example config (committed, no secrets)
├── prompts/               # LLM prompt templates
│   ├── project-status.md  # Synthesize project overview
│   ├── release-notes.md   # Generate release documentation
│   ├── jira-digest.md     # Summarize Jira activity
│   ├── confluence-sync.md # Distill Confluence pages
│   ├── system-overview.md # Document a system/service
│   ├── decision-log.md    # Extract and track decisions
│   └── drift-detect.md    # Detect doc vs reality drift
├── wiki/                  # Generated wiki output
│   ├── projects/          # One file per project
│   ├── releases/          # Release notes and history
│   ├── status/            # Current sprint/iteration status
│   ├── systems/           # System architecture docs
│   └── decisions/         # Decision records
├── .cache/                # Raw API response cache (gitignored)
├── src/                   # Source code
│   ├── cli.py             # CLI entry point
│   ├── config.py          # Config loader
│   ├── sources/           # Data source connectors
│   │   ├── jira.py
│   │   ├── confluence.py
│   │   ├── github.py
│   │   └── base.py        # Abstract source interface
│   ├── synthesis/         # LLM synthesis engine
│   │   ├── engine.py      # Provider-agnostic LLM caller
│   │   ├── prompts.py     # Prompt template loader
│   │   └── providers/     # LLM provider implementations
│   │       ├── anthropic.py
│   │       ├── openai.py
│   │       └── base.py
│   ├── wiki/              # Wiki page generator
│   │   ├── writer.py      # Markdown file writer
│   │   ├── frontmatter.py # YAML frontmatter handler
│   │   └── templates.py   # Page structure templates
│   └── utils/
│       ├── cache.py       # API response caching
│       ├── git.py         # Git commit automation
│       └── scheduler.py   # Simple cron-like scheduler
└── tests/
```

## Key Design Principles

1. **File-first** — Everything is a markdown file. No database. The wiki/ directory IS the product.
2. **Provider-agnostic** — LLM calls go through an abstract interface. Anthropic, OpenAI, local models all plug in the same way.
3. **Incremental** — Only re-synthesize pages when source data changes. Cache raw API responses.
4. **Transparent** — Every wiki page has YAML frontmatter showing sources, last updated, and what changed.
5. **Offline-capable** — Once cached, synthesis works without API connectivity to sources.
6. **No secrets in code** — Config file with tokens is gitignored. Example config is committed.

## Coding Standards

- Python 3.10+ (match/case OK, type hints required)
- Use `httpx` for async HTTP (not requests)
- Use `click` for CLI
- Use `pyyaml` for config
- Use `pydantic` for data models
- Keep files under 300 lines — split if larger
- Tests with `pytest`
- No classes where functions suffice
- Docstrings on public functions (Google style)
- Type hints on all function signatures

## Config Format

```yaml
# config.yaml
llm:
  provider: anthropic  # or: openai, ollama, custom
  model: claude-sonnet-4-20250514
  api_key_env: ANTHROPIC_API_KEY  # read from env var, never stored

sources:
  jira:
    base_url: https://company.atlassian.net
    email: user@company.com
    api_token_env: JIRA_API_TOKEN
    projects:
      - key: PROJ1
        name: "Project Alpha"
      - key: PROJ2
        name: "Project Beta"

  confluence:
    base_url: https://company.atlassian.net/wiki
    email: user@company.com
    api_token_env: CONFLUENCE_API_TOKEN
    spaces:
      - key: ENG
        name: "Engineering"
      - key: ARCH
        name: "Architecture"

  github:
    api_token_env: GITHUB_TOKEN
    repos:
      - owner/repo-name

wiki:
  output_dir: ./wiki
  git_auto_commit: true
  commit_message_prefix: "[wiki-sync]"

schedule:
  interval_minutes: 60  # how often to run full sync
```

## CLI Commands to Implement

```bash
# Full sync — fetch all sources, synthesize all pages
wiki sync

# Sync specific source only
wiki sync --source jira
wiki sync --source confluence

# Sync specific project
wiki sync --project PROJ1

# One-off query against the wiki
wiki ask "What's the status of Project Alpha?"

# Show what would change without writing
wiki sync --dry-run

# Initialize config from template
wiki init

# List configured sources and their status
wiki sources

# Force re-synthesis of a specific page
wiki rebuild wiki/projects/project-alpha.md
```

## When Implementing Features

- Start with the **Jira connector** — it has the highest value density
- The `wiki ask` command is a stretch goal, not MVP
- Don't over-engineer the scheduler — `time.sleep()` in a loop is fine for v1
- Cache raw API responses as JSON in `.cache/` with timestamp-based filenames
- Frontmatter is mandatory on every wiki page — it's how we track provenance

## Git Commit Conventions

- `feat:` new feature
- `fix:` bug fix
- `docs:` documentation only
- `refactor:` code restructuring
- `test:` test additions
- `chore:` maintenance/config

## What NOT To Build

- No web server or UI (the filesystem IS the UI, plus any markdown viewer)
- No user auth (single user, local machine)
- No database (files only)
- No Docker (runs directly with Python)
- No real-time streaming (batch sync on schedule)
