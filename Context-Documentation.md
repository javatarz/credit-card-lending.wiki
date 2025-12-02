# Context Documentation System

> **intelligent Engineering (iE)** is a framework for leveraging AI throughout the entire Software Development Lifecycle. Rather than replacing the SDLC, iE applies AI assistance across all phases—research, analysis, design, build, test, deploy, and feedback—to reduce administrative overhead and empower teams to focus on strategy and creativity.

This page describes the context documentation system optimized for intelligent Engineering tools like Claude Code to understand and work effectively with the codebase.

## Purpose

While this Wiki serves **human readers** with detailed design docs, diagrams, and narratives, the `docs/context/` directory in the repo serves **iE tools** with dense, factual, structured information they can quickly parse.

| Documentation | Audience | Location | Purpose |
|---------------|----------|----------|---------|
| Wiki | Humans | GitHub Wiki | Deep dives, rationale, diagrams |
| Context docs | iE tools | `docs/context/` | Facts, current state, dense summaries |
| ADRs | Both | `docs/adr/` | Technical decisions |

## How It Works

### For New Developers

When you start Claude Code on this project, it automatically loads `CLAUDE.md` which instructs it to:

1. Read `docs/context/overview.md` for system understanding
2. Check `docs/context/glossary.md` for domain terms
3. Read relevant domain/module docs for specific questions
4. Check `docs/context/current-state.md` for what's built vs planned

**Example interactions:**
- "What is this system?" → Claude reads overview.md
- "How does customer registration work?" → Claude reads domain/customer.md and modules/customer-module.md
- "What's built so far?" → Claude reads current-state.md

### For Active Development

When completing stories, context docs must be kept in sync:

1. **Story template** includes "Context Docs to Update" section
2. **CLAUDE.md** instructs Claude to prompt for updates after completing work
3. **`/update-context` command** provides systematic review of recent changes
4. **Definition of Done** requires context docs to be updated

## Context Doc Structure

```
docs/context/
├── overview.md           # System architecture summary
├── glossary.md           # Domain terminology
├── domain/
│   └── customer.md       # Customer lifecycle, business rules
├── modules/
│   └── customer-module.md # Module boundaries, APIs
├── integrations.md       # External systems
├── conventions.md        # Code patterns, standards
└── current-state.md      # What's built vs planned
```

### When to Create New Files

| Scenario | Action |
|----------|--------|
| New domain entity (e.g., Account) | Create `docs/context/domain/account.md` |
| New module created | Create `docs/context/modules/<name>-module.md` |
| New external integration | Update `docs/context/integrations.md` |
| New code pattern established | Update `docs/context/conventions.md` |
| Feature completed | Update `docs/context/current-state.md` |

## Keeping Docs in Sync

### Wiki vs Context Docs

These don't need to contain identical information:

- **Wiki**: "Why did we choose modular monolith? Here's the analysis..." (narrative)
- **Context docs**: "Architecture: Modular monolith. Modules communicate via events." (facts)

### Update Workflow

1. Complete a story
2. Check "Context Docs to Update" in the story
3. Update relevant context docs
4. Commit context changes with code changes
5. Run `/update-context` periodically to catch missed updates

### Definition of Done

A story is **not complete** until context docs are updated for:
- Domain rules or entity lifecycle changes
- Module boundaries or public API changes
- Architecture or integration changes
- New features (always update `current-state.md`)

## Commands

| Command | Purpose |
|---------|---------|
| `/update-context` | Review recent changes and closed stories, suggest context updates |
| `/pickup` | Pick up next prioritized story |

## Related

- [[Architecture]] - Full system architecture
- [[MVP]] - MVP scope definition
- [CLAUDE.md](https://github.com/javatarz/credit-card-lending/blob/main/CLAUDE.md) - Project guidelines for Claude Code
