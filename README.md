```
   ███████╗██╗  ██╗██╗██╗     ██╗     ███████╗
   ██╔════╝██║ ██╔╝██║██║     ██║     ╚══███╔╝
   ███████╗█████╔╝ ██║██║     ██║       ███╔╝
   ╚════██║██╔═██╗ ██║██║     ██║      ███╔╝
   ███████║██║  ██╗██║███████╗███████╗███████╗
   ╚══════╝╚═╝  ╚═╝╚═╝╚══════╝╚══════╝╚══════╝
        a personal toolbelt for Claude Code
```

# skillz

A collection of [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) I lean on day-to-day. Each folder is a self-contained skill: a `SKILL.md` (the instructions Claude follows) plus any reference material it pulls in on demand.

Most are tuned for **.NET / ASP.NET Core** work, but the workflow skills (`session-start`, `spec`, `implement`, `post-work`, `git-workflow`) are stack-agnostic and form the backbone of how I ship features.

---

## The core workflow

These five skills are designed to chain together. Each one ends at a human checkpoint, then hands off to the next:

```
  session-start  →  spec  →  implement  →  post-work  →  git-workflow
       │             │           │             │              │
    orient        define       build        update         commit,
   yourself     the work     it (TDD)        docs        push, open PR
```

| Step              | What it does                                                                       |
| ----------------- | ---------------------------------------------------------------------------------- |
| **session-start** | Reads the project's foundation docs and tells you what's next. Always run first.   |
| **spec**          | Interviews you, then writes an approvable spec to `docs/decisions/<branch>/spec.md`. |
| **implement**     | Builds the spec one acceptance criterion at a time, RED → GREEN → REFACTOR.        |
| **post-work**     | Updates living docs (architecture, roadmap, changelog) and writes implementation notes. |
| **git-workflow**  | Generates the branch, conventional commits, push command, and PR body.             |

Each step is gated — nothing rolls forward until you say so.

---

## The rest of the toolbelt

### Design & architecture
- **[design-an-interface](design-an-interface/SKILL.md)** — Generates 2–3 competing API designs, forces a tradeoff conversation, picks one.
- **[dotnet-api-design](dotnet-api-design/SKILL.md)** — Audits an existing ASP.NET Core API for production readiness, or scaffolds a new one. Five must-haves, scored.
- **[improve-codebase-architecture](improve-codebase-architecture/SKILL.md)** — Hunts for shallow modules, fat controllers, and EF Core leaks; proposes deep-module refactors as GitHub RFCs.

### Build & test
- **[tdd](tdd/SKILL.md)** — Red-green-refactor loop tuned for xUnit + Moq + FluentAssertions + WebApplicationFactory + TestContainers.
- **[ef-migration-plan](ef-migration-plan/SKILL.md)** — Plan, review, and deploy EF Core migrations safely. Catches zero-downtime violations before they hit prod.

### Review & QA
- **[review](review/SKILL.md)** — The HITL gate before push. Produces a structured report anchored to PRD success criteria; the report becomes the PR body.
- **[qa](qa/SKILL.md)** — Interactive QA session. You describe bugs in plain language; durable GitHub issues come out the other side.
- **[grill-me](grill-me/SKILL.md)** — Stress-tests a plan or design by interviewing you relentlessly until every branch of the decision tree is resolved.

### Learning & guardrails
- **[codebase-trivia](codebase-trivia/SKILL.md)** — Quizzes you on your own codebase. Architecture, patterns, DDD, async, DI — Mermaid diagrams included.
- **[git-guardrails-claude-code](git-guardrails-claude-code/SKILL.md)** — Drops a guardrails block into `CLAUDE.md` so an agent can't run destructive git or migration commands without sign-off.

---

## Installing

Clone into your Claude skills directory:

```sh
git clone https://github.com/<you>/SKILLS.git ~/.claude/skills
```

Or symlink individual skills if you only want a few. Claude Code will pick them up automatically — invoke any of them by name (`/spec`, `/implement`, etc.) or describe what you want and Claude will route to the right one.

---

## Contributing / forking

These are *my* defaults — opinionated about .NET, conservative about migrations, strict about HITL gates. Fork freely and bend them to your stack. Each `SKILL.md` is plain Markdown; the frontmatter `description` is what Claude uses to decide when to invoke the skill, so write it like a routing hint.

Happy hacking.
