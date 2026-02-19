# optimize_HUB — Agentic Knowledge Engine

A personal knowledge actualization engine that connects to tools you already use, captures knowledge flowing through them, and surfaces the right knowledge at the right time.

## The Problem

Knowledge workers accumulate thousands of notes, emails, tasks, and documents across dozens of tools. The information exists — but finding the right piece at the right moment is the bottleneck. Search helps, but it requires you to know what you're looking for.

## The Solution

optimize_HUB is an AI-powered engine that sits on top of your existing tools and actively works with your knowledge:

```
┌──────────────────────────────────────────────┐
│                 optimize_HUB                  │
│                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │ Director │  │ Context  │  │ Knowledge│   │
│  │          │  │Diffusion │  │  Models  │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       └──────────────┼─────────────┘         │
│                      │                       │
│  ┌───────────────────┼───────────────────┐   │
│  │            Agent Network              │   │
│  │  Vault | Project | Synthesizer |      │   │
│  │  Connections | Infrastructure         │   │
│  └───────────────────┼───────────────────┘   │
└──────────────────────┼───────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   ┌────┴────┐   ┌─────┴────┐  ┌─────┴────┐
   │Obsidian │   │  Gmail   │  │  Notion  │
   │ (1,900+ │   │          │  │          │
   │  notes) │   │          │  │          │
   └─────────┘   └──────────┘  └──────────┘
        │              │              │
   ┌────┴────┐   ┌─────┴────┐
   │ Apple   │   │ Calendar │
   │Services │   │          │
   └─────────┘   └──────────┘
```

## Core Systems

| System | What It Does |
|--------|-------------|
| **Director** | Natural language interface — understands intent and routes to the right agent |
| **Context Diffusion** | Selects and compresses relevant notes to fit within AI context windows |
| **Knowledge Models** | Structured understanding of your knowledge base — clusters, relationships, gaps |
| **Agent Network** | Specialized agents for vault management, project tracking, research synthesis, and integrations |
| **Protocol 7** | Three-layer progressive disclosure system for efficient context loading |

## Scale

| Metric | Value |
|--------|-------|
| **Codebase** | 15,000+ lines of Python |
| **Vault** | 1,900+ notes managed |
| **Integrations** | Obsidian, Notion, Gmail, Apple Reminders, Apple Calendar, iMessage, Signal |
| **Protocol** | MCP (Model Context Protocol) server for AI-native tool access |
| **Tests** | 140+ automated tests |

## Tech Stack

- **Language:** Python 3.11+
- **CLI Framework:** Typer
- **MCP Server:** FastMCP
- **AI Integration:** LLM-agnostic (supports Anthropic, OpenRouter, Ollama)
- **Knowledge Store:** Obsidian vault with YAML frontmatter
- **Build System:** Hatchling + UV
- **Quality:** Ruff, mypy strict, automated test quality gate

## Key Innovations

**Context Diffusion** — Instead of dumping raw notes into an AI context window, the system builds knowledge models of your vault and uses them to select and compress the most relevant information for any given query. This means better answers with less token waste.

**Protocol 7** — A three-layer context loading protocol (800-token manifest, area indexes on demand, individual documents when needed) that gives AI systems efficient access to large knowledge bases without overwhelming their context windows.

**Agent Network** — Five specialized domain agents, each with defined responsibilities and boundaries, coordinated by a central director. The system dispatches by domain, not by complexity.

## Architecture

[View full architecture diagram](architecture.png)

[![optimize_HUB Architecture](architecture.png)](architecture.png)

The system processes every query through six stages: initialization, privacy/security gating, query classification, context diffusion, agentic action, and output synthesis. The Director orchestrates the full pipeline, dispatching to domain-specific agents and assembling results.

## Status

| | |
|---|---|
| **Stage** | Active development, daily personal use |
| **Code** | Private repository (available on request for interviews) |
| **Architecture** | Documented in `docs/adr/` (17 Architecture Decision Records) |

## Author

**Joshua Field** — CA Bar Attorney & AI Builder
- [GitHub](https://github.com/fieldjoshua)
- [LinkedIn](https://linkedin.com/in/joshuafield)
- [forresterfield.com](https://forresterfield.com)
