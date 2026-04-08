# Team LLM Wiki

A local CLI tool that builds a living knowledge wiki from your team's Jira, Confluence, and GitHub data. An LLM reads your enterprise tools and compiles a clean, searchable, version-controlled wiki — so you don't have to.

## The Problem

Your team's knowledge is scattered across Jira boards, Confluence spaces, GitHub repos, Slack threads, and meeting notes. Finding "what's the current status of Project X?" means opening 4 tabs and piecing it together yourself.

## The Solution

Team LLM Wiki polls your sources on a schedule, feeds the data through LLM-powered synthesis prompts, and outputs structured markdown pages. The wiki is a git repo, so you get full version history and can share it with teammates.

```
Jira + Confluence + GitHub  →  LLM Synthesis  →  Markdown Wiki (git repo)
```

## What It Produces

```
wiki/
├── projects/
│   ├── project-alpha.md      # Auto-generated project overview
│   └── project-beta.md
├── status/
│   ├── sprint-current.md     # What's happening this sprint
│   ├── drift-report.md       # Docs that need updating
│   └── dependencies.md       # Cross-project dependencies
├── releases/
│   ├── alpha-v2.3.md         # Release notes
│   └── beta-v1.0.md
├── systems/
│   └── payment-service.md    # System documentation
└── decisions/
    └── 2026-q1.md            # Architectural decisions log
```

Every page has YAML frontmatter tracking sources, timestamps, and content hashes.

## Quick Start

```bash
# 1. Clone this repo
git clone https://github.com/tfatykhov/team-llm-wiki.git
cd team-llm-wiki

# 2. Set up Python environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Configure
cp config.example.yaml config.yaml
# Edit config.yaml with your Jira/Confluence/GitHub credentials

# 4. Set API keys as environment variables
export ANTHROPIC_API_KEY=sk-ant-...
export JIRA_API_TOKEN=...
export CONFLUENCE_API_TOKEN=...
export GITHUB_TOKEN=ghp_...

# 5. Run
wiki sync              # Full sync
wiki sync --dry-run    # Preview without writing
wiki watch             # Continuous sync on schedule
```

## CLI Commands

- **`wiki init`** — Create config from template, set up directories
- **`wiki sync`** — Fetch all sources, synthesize, write wiki pages
- **`wiki sync --source jira`** — Sync one source only
- **`wiki sync --project PROJ1`** — Sync one project only
- **`wiki sync --dry-run`** — Show changes without writing
- **`wiki sources`** — Check connection status for all sources
- **`wiki rebuild <path>`** — Force re-synthesis of a specific page
- **`wiki ask "question"`** — Query the wiki (stretch goal)
- **`wiki cache clear`** — Purge cached API responses
- **`wiki cost`** — Show LLM usage and estimated cost
- **`wiki watch`** — Run sync on a schedule (foreground)

## How It Works

1. **Fetch** — Connectors pull data from Jira (via REST API + JQL), Confluence (CQL), and GitHub (GraphQL/REST). Raw responses are cached locally.

2. **Synthesize** — Cached data is injected into prompt templates (see `prompts/` directory). The LLM produces clean, structured markdown.

3. **Write** — Output is diffed against existing pages. Only changed pages are overwritten. YAML frontmatter tracks provenance.

4. **Commit** — Changed files are auto-committed to git with a descriptive message.

## Prompt Templates

The `prompts/` directory contains the LLM instructions for each synthesis type:

| Prompt | Purpose |
|--------|---------|
| `project-status.md` | Synthesize project overview from all sources |
| `jira-digest.md` | Summarize sprint activity and team workload |
| `confluence-sync.md` | Distill Confluence pages into summaries |
| `release-notes.md` | Generate release documentation |
| `system-overview.md` | Document a system/service |
| `decision-log.md` | Extract decisions from discussions |
| `drift-detect.md` | Find stale or contradictory documentation |

Prompts use `{{VARIABLE}}` placeholders that are filled at runtime. Customize them to match your team's style.

## LLM Provider Support

Designed to work with any LLM provider:

- **Anthropic Claude** (default) — best synthesis quality
- **OpenAI GPT-4** — widely available
- **Ollama** (local) — free, private, no data leaves your machine
- **Any OpenAI-compatible API** — LM Studio, Together, Groq, etc.

Set the provider in `config.yaml`. The synthesis engine abstracts the API differences.

## Project Documents

- **[DESIGN.md](DESIGN.md)** — Full architecture and design document
- **[FEATURE_SPEC.md](FEATURE_SPEC.md)** — Feature specification (stack-agnostic)
- **[claude.md](claude.md)** — Claude Code project instructions

## Privacy & Security

- API tokens are **never** stored in config files — referenced as environment variable names
- `config.yaml` is gitignored
- Cached API responses are gitignored
- No telemetry, no external calls except your configured sources and LLM provider
- Run Ollama for fully local, offline synthesis

## License

MIT
