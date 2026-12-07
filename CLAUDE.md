# CLAUDE.md

Claude Code guide for this repository (Avaliator — Java/Spring Boot microservices).

The source of truth for AI agent rules is `.github/generics-code-instructions.md`, imported
below. This file only adds what is specific to Claude Code.

@.github/generics-code-instructions.md

## Codebase notes

- Packages follow `com.project.<service>.<bounded-context>.{domain,application,infrastruct,config}`.
  Note the spelling `infrastruct` (no "ure") — keep it.
- Each service owns its own PostgreSQL schema, managed by Flyway migrations in
  `src/main/resources/db/migration`.
- `project-foundation/development-plan.md` tracks implementation status; update it when a
  stage is completed.

## Commands

Always run from the service folder:

```bash
(cd <service> && ./mvnw clean package -DskipTests)            # build
(cd <service> && ./mvnw test)                                 # all tests
(cd <service> && ./mvnw test -Dtest=SomeClassTest)            # one test class
(cd <service> && ./mvnw test -Dtest=SomeClassTest#methodName) # one test method
```

## Subagents (`.claude/agents/`)

Delivery flow, in order:

1. `business-logic-expert` — business rules, user stories, acceptance criteria. No code.
2. `software-architect` — boundaries, contracts, integration and NFR decisions. No production code.
3. `software-development-engineer-in-test` — TDD Red phase: write failing tests first.
4. `software-development-engineer-in-coding` — TDD Green/Refactor: production code that passes the tests.

`dev-leader` builds the implementation snapshot and updates the roadmap in
`project-foundation/development-plan.md`.

Subagents cannot ask the user questions while running. Agents with an approval gate
(`business-logic-expert`, `software-architect`) return a draft and the list of files they would
change; relay it to the user and re-run the agent with the approval stated in the prompt.

## Rules

- Write all code, comments, documentation, commit messages and PR text in English.
- Never read, print or commit `.env` (it holds credentials). Use `.env.example` as reference.
- Do not run `scripts/reset.sh`, `scripts/down.sh` or k8s cluster commands without confirmation.
