# Team LLM Wiki

An enterprise team knowledge base that builds and maintains itself.

Based on the [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) by Andrej Karpathy — adapted for enterprise teams with Confluence, Jira, GitHub, and Slack integration.

## What is this?

Instead of RAG (re-deriving answers from raw documents every time), an LLM agent **compiles** your team's knowledge into a persistent, interlinked wiki. It reads Confluence pages, Jira tickets, GitHub PRs, meeting transcripts, and Slack threads — then synthesizes them into always-current project pages, status dashboards, decision records, and more.

**The LLM does the maintenance. You do the thinking.**

## Quick Start

> 🚧 Under active design — see [DESIGN.md](DESIGN.md) for the full architecture and roadmap.

## Key Features (Planned)

- **Living project pages** — auto-updated from Jira, Confluence, and GitHub
- **Cross-source synthesis** — connects Jira tickets to Confluence docs to GitHub PRs
- **Sprint status dashboards** — generated from Jira sprint boards
- **"Ask the Wiki" interface** — CLI, Slack bot, or web UI
- **Drift detection** — flags when docs and implementation diverge
- **Weekly digests** — auto-generated team-wide summaries
- **Decision tracking** — ADRs extracted from meetings and Confluence
- **Institutional memory** — onboarding-ready knowledge base

## Architecture

Three layers:
1. **Raw Sources** — immutable: Confluence, Jira, GitHub, Slack, meeting transcripts
2. **Wiki** — LLM-generated markdown: project pages, status dashboards, decision records
3. **Schema** — conventions, templates, and workflows that govern the LLM

The wiki is just markdown files in Git. Browse with Obsidian, VS Code, GitHub, or any text editor.

## License

MIT
