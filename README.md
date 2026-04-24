# Project Name

## Overview
[Project description]

## Memory System
This project uses Claude Code's memory system to maintain context across sessions.

- `CLAUDE.md` — persistent instructions, loaded every session
- `.claude/knowledge/` — auto-compiled knowledge base from past sessions
- `.claude/logs/` — daily session logs
- `docs/decisions/` — architecture and design decisions

## Getting Started
1. Clone this repo
2. Open in Claude Code: `claude .`
3. Claude will automatically load context from CLAUDE.md and knowledge base
