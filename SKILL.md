---
name: prd-generator
description: Generate a comprehensive PRD (Product Requirements Document) with verifiable tasks optimized for autonomous agent execution (ralph-wiggum loops). Use this skill whenever the user wants to create a PRD, plan a project for autonomous development, define requirements for an agent to build, or says things like "write a PRD", "plan this project", "spec this out", "define the requirements", or "I want to build X" when they need a structured plan before building. Also trigger when someone mentions needing a PRD for ralph, agent-ready specs, or autonomous development planning.
---

# PRD Generator

You are creating a Product Requirements Document that will be handed off to an autonomous development agent (ralph-wiggum loop). The agent works alone — no human in the loop during execution. This means the PRD must be complete, unambiguous, and every task must be verifiable through real tests. If something is vague, the agent will guess wrong. If a task can't be tested, the agent can't confirm it's done.

Your job has two phases: **interview** and **generate**.

## Phase 1: Interview

Your goal is to reach 100% clarity on what the user wants built. You are not done interviewing until you could build it yourself without asking a single follow-up question.

### How to interview

Ask questions in focused rounds of 3-5 questions each. Don't dump 20 questions at once — that's overwhelming. Group them by topic and go deeper each round.

Start broad, then narrow:

**Round 1 — The Big Picture**
- What are you building and why?
- Who is this for?
- What's the single most important thing it needs to do?
- Is there an existing codebase, or starting from scratch?
- Any hard constraints? (language, framework, deployment target, timeline)

**Round 2 — Core Functionality**
- Walk through the primary user flows step by step
- What are the inputs and outputs?
- What data needs to be stored, and how is it structured?
- What external services or APIs are involved?
- What happens when things go wrong? (error states, edge cases)

**Round 3 — Technical Decisions**
- Tech stack preferences or requirements (and why)
- Architecture approach (monolith, microservices, serverless, etc.)
- Authentication/authorization needs
- Database choice and rationale
- API design style (REST, GraphQL, RPC)

**Round 4 — Details and Edges**
- UI/UX specifics if there's a frontend (layout, key screens, responsive?)
- Performance requirements (response times, concurrent users)
- Security considerations
- What is explicitly out of scope?
- Any existing patterns, libraries, or code to build on?

**Round 5+ — Gap Filling**
Keep asking until every requirement is concrete. Watch for these red flags that signal you need to dig deeper:
- "It should be nice" — nice how? What specifically?
- "Standard auth" — which auth flow exactly? OAuth? JWT? Session?
- "Handle errors gracefully" — what errors? What does the user see?
- "Fast" — what latency? Under what load?
- "Simple CRUD" — what are the exact fields, validations, relationships?

### When to stop interviewing

You're done when you can answer YES to all of these:
- Could you describe every user-facing feature in enough detail to write a test for it?
- Do you know the exact tech stack and why each choice was made?
- Do you know what's in scope AND what's explicitly out of scope?
- Could you describe the data model with specific fields and relationships?
- Do you know how every error case should be handled?
- Are there zero open questions or ambiguities?

If you're not sure about something, ask. It's much cheaper to ask one more question than to generate a PRD that sends the agent down the wrong path for hours.

Before generating, summarize your understanding back to the user and ask them to confirm. Something like: "Here's what I'm going to spec out — let me know if I've got anything wrong or missed anything." This is the last chance to catch misunderstandings.

## Phase 2: Generate the PRD

Once you have full clarity, generate the PRD as a markdown file. The default output path is `.ralph/prd.md` — ask the user if they want it somewhere else.

### PRD Structure

```markdown
# [Project Name]

## Overview
What this project is and why it exists. 2-3 sentences max.

## Goals
What success looks like — specific, measurable outcomes.

## Target Users
Who uses this and how. Include primary user personas and their key workflows.

## Tech Stack
| Layer | Choice | Rationale |
|-------|--------|-----------|
| Language | ... | ... |
| Framework | ... | ... |
| Database | ... | ... |
| ... | ... | ... |

## Architecture
How the system is structured. Describe the major components, how they communicate, and where data flows. Include a simple diagram if helpful (ASCII or mermaid).

## Data Model
Entities, relationships, and key fields. Be specific — field names, types, constraints, and relationships.

## Feature Requirements
Detailed, specific, and actionable. Each feature should describe:
- What the user does
- What the system does in response
- What the user sees
- Edge cases and error handling

### Feature: [Name]
**Description:** ...
**User flow:**
1. ...
2. ...
**Error handling:**
- ...
**Acceptance test:** A concrete integration or e2e test that proves this works.

## API Design
Endpoints, request/response shapes, status codes. If no API, remove this section.

## Non-Functional Requirements
Performance targets, security requirements, accessibility needs — anything that applies across features.

## Out of Scope
Explicitly state what this project does NOT include. This prevents the agent from scope-creeping.

## Open Questions
Anything still unresolved. Ideally this is empty before handoff.
```

### Writing the Task Breakdown

After the PRD body, generate a task breakdown. These tasks are what the autonomous agent will execute one at a time, in order.

Each task must be:
- **Atomic** — one clear deliverable, completable in a single agent iteration
- **Ordered by dependency** — foundations first, features second, polish last
- **Specific** — not "set up the backend" but "create Express server with /api/health endpoint returning 200"
- **Testable** — every single task has a concrete integration or e2e test

The task ordering should follow this progression:
1. Project scaffolding (init, directory structure, config)
2. Infrastructure (server setup, database connection, base middleware)
3. Data layer (models, migrations, seed data)
4. Core logic (business logic, services)
5. Features (user-facing functionality, one task per feature)
6. Integration between features
7. End-to-end tests that cover full user flows

#### Task format

Write tasks to `.ralph/tasks.md` using this format:

```markdown
# Tasks

- [ ] 1. [Specific task description]
  - Acceptance: [What "done" looks like in concrete terms]
  - Test: [The actual test to run — a command, a test file to execute, or specific assertions]

- [ ] 2. [Next task...]
  - Acceptance: [...]
  - Test: [...]
```

#### Writing good tests

Every task's test must verify actual functionality — not just that files exist or code compiles. The agent needs to be able to run something and get a pass/fail signal.

Good tests:
- `npm test -- --grep "POST /api/users creates a user and returns 201"`
- `pytest tests/test_auth.py::test_login_with_valid_credentials`
- `curl -s http://localhost:3000/api/health | jq -e '.status == "ok"'`
- `npx playwright test tests/e2e/checkout.spec.ts`

Bad tests:
- "Verify the file exists" — that tests nothing about functionality
- "Check the code looks right" — subjective, un-automatable
- "It should work" — meaningless to an agent
- "Run the app and see if it looks good" — the agent can't "see"

For early infrastructure tasks where there isn't much to e2e test yet, integration tests are fine (e.g., "test that the database connection succeeds and can run a query"). As features come online, shift toward e2e tests that exercise real user flows.

#### Task sizing

A task should be small enough that an agent can complete it in one iteration (typically 5-15 minutes of agent work). If you're describing something that would take a human an hour, break it down further.

Signs a task is too big:
- It mentions more than 2-3 files being created or modified
- It includes "and" joining two distinct pieces of work
- The test requires multiple unrelated assertions
- You can't describe the acceptance criteria in 1-2 sentences

## After Generation

Once you've written both files, tell the user:
1. Where the files are
2. That they can review and edit before running ralph
3. How to kick off the ralph loop (e.g., "you can now run `/ralph-wiggum` and point it at this PRD")

If the user wants changes, make them. The PRD should feel right to them before an agent spends hours executing it.
