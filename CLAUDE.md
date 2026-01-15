# CLAUDE.md

This file provides guidance to Claude Code when working on this project.

## Project Overview

A language learning web application that enables users to learn languages through AI-powered conversational lessons with customizable personas. The app tracks vocabulary mastery, grammar patterns, and learning progress across multiple languages.

**Status:** Pre-implementation (specs and documentation complete)

## Project Structure

```
/
├── .claude/
│   └── agents/
│       └── task-runner.md      # Subagent for executing tasks from tasks.md
├── specs/
│   └── init/
│       ├── requirements.md     # 74 requirements in EARS format
│       ├── design.md           # Architecture, data models, API specs
│       └── tasks.md            # 34 tasks organized into 13 phases
├── docs/
│   └── styleguide.md           # Glassmorphism UI, components, SVG specs
├── frontend/                   # (not yet created)
├── backend/                    # (not yet created)
└── CLAUDE.md                   # This file
```

## Key Documentation

| Document | Purpose | Location |
|----------|---------|----------|
| Requirements | EARS-format requirements (AUTH, DASH, LESSON, ROLE, SOCIAL, etc.) | `specs/init/requirements.md` |
| Design | Architecture diagrams, ERD, API endpoints, tech stack | `specs/init/design.md` |
| Tasks | Implementation task list with dependencies and status | `specs/init/tasks.md` |
| Style Guide | Glassmorphism design system, components, SVG specs | `docs/styleguide.md` |

## Tech Stack (Planned)

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, TanStack Query, Zustand, Framer Motion
- **Backend:** Node.js, TypeScript, Express, Prisma ORM
- **Database:** PostgreSQL (Docker for local dev)
- **AI:** OpenAI SDK (voice agents, image generation, chat completions)

## Commands

### Task Runner

Use the `task-runner` subagent to execute tasks:

- `run` - Execute next available task
- `run task N` - Execute specific task N (e.g., `run task 2`)
- `run task N.M` - Execute specific subtask (e.g., `run task 2.3`)
- `status` - Report current task status
- `continue` - Resume from last in-progress item

Task status markers in `specs/init/tasks.md`:
- `[ ]` Not started
- `[~]` In progress
- `[x]` Complete

### Development (once implemented)

```bash
# Start PostgreSQL
docker-compose up -d

# Install dependencies
npm install

# Run database migrations
npm run db:migrate

# Start development servers
npm run dev
```

## Implementation Notes

### Current Phase

Phase 1: Project Setup & Infrastructure (not started)

### Dependency Graph

Tasks must be completed in order based on dependencies. See the dependency graph at the bottom of `specs/init/tasks.md`.

### After Completing Tasks

1. Update task status in `specs/init/tasks.md`
2. Update relevant documentation if APIs or architecture changed
3. Add new sections to this file for implemented features
4. Commit changes with descriptive message

---

## Implemented Features

*None yet - project is in pre-implementation phase*

<!--
As features are implemented, add a pointer here and detailed docs in docs/:

## Authentication
See: [docs/authentication.md](docs/authentication.md)

## Database
See: [docs/database.md](docs/database.md)
-->
