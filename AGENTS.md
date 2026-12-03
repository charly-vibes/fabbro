<!-- PODRAS:START -->
## podras

- Run `podras brief --json` first; it is the machine-readable status contract.
- Check freshness before inference: stale or missing sources are warnings, not facts.
- Beads owns issue lifecycle; focus is intent, not permission.
- Never silently change focus or unpark an item; ask the human and use the verbs.
- Never hand-edit committed renders; regenerate them with `podras brief --write`.
- Roadmap `later`/`shaping`/`deferred` items are not requirements; no-gos are hard constraints.
- Never edit `.podras/roadmap.toml`; admission, deferral and kill are human decisions.

<!-- provenance: generator=podras version=0.13.2 source=PODRAS sha=1ace28e8 -->
<!-- PODRAS:END -->

# AGENTS.md - Fabbro Development Workflow

This document outlines the development philosophy and process for building `fabbro`. It is designed to ensure high-quality, maintainable code through a structured, test-driven methodology.

## Project Structure

```
fabbro/
├── specs/           # Gherkin .feature files (living documentation)
├── research/        # Research documents (YYYY-MM-DD-topic.md)
├── plans/           # Implementation plans (YYYY-MM-DD-description.md)
├── handoffs/        # Session handoff documents for context transfer
├── debates/         # Design debates and decision records
├── .agents/commands/  # Agent workflow commands
└── .claude/commands/  # Claude Code slash commands (symlinked)
```

## Running Locally

Use `just` commands to build and test fabbro during development:

```bash
# Build and run with arguments (fastest iteration)
just run init
just run review --stdin < file.go

# Install to ~/go/bin for testing from any directory
just install

# Run tests
just test                  # Unit tests (Tier 1) - fast, <1s
just test-integration      # Integration tests (Tier 2) - real files
just test-fuzz             # Fuzz tests (Tier 3) - 3s per target
just test-all              # All tiers - <15s total
```

## TUI Testing with MCP

Fabbro has a TUI component that requires visual/interactive testing. We use `mcp-tui-test` for automated TUI testing via MCP (Model Context Protocol).

### Setup

```bash
just setup-mcp-tui         # Clone mcp-tui-test to .mcp-servers/
```

### Running TUI Tests

```bash
just test-tui              # Start Amp with mcp-tui-test MCP server (default)
just test-tui claude       # Start Claude Code with mcp-tui-test MCP server
just agent-tui             # Ad-hoc Amp session with TUI testing capability
just agent-tui claude      # Ad-hoc Claude Code session with TUI testing capability
```

### Workflow

1. Run `just test-tui` (or `just test-tui claude`) to start an agent session with the TUI testing MCP server
2. Load the tui-test skill: `/skill tui-test`
3. Ask the agent to "run all TUI integration tests"
4. The MCP server provides tools to capture screenshots, send keystrokes, and verify TUI state

### MCP Server Location

The `mcp-tui-test` server lives in `.mcp-servers/mcp-tui-test/` and is a Python project run via `uv`.

## Available Commands

Commands are available as slash commands in Claude Code:

- `/create_plan` - Create implementation plans → outputs to `plans/`
- `/implement_plan` - Execute approved plans following TDD
- `/research_codebase` - Document codebase as-is → outputs to `research/`
- `/commit` - Create git commits with user approval
- `/create_handoff` - Create handoff document → outputs to `handoffs/`
- `/resume_handoff` - Resume work from a handoff document

## Core Philosophy

1.  **Local First**: `fabbro` is a tool for individual developers on their local machine. The architecture must prioritize simplicity, reliability, and offline-first functionality. There are no server components.

2.  **Tidy First**: We follow Kent Beck's "Tidy First?" approach rigorously:
    - **Before adding new code**, look for small structural improvements (tidyings)
    - Tidyings are tiny, safe refactorings: rename, extract, inline, reorder
    - Each tidying is a separate commit (prefixed with `refactor:`)
    - Tidyings make the subsequent behavior change easier to write and review
    - If you can't tidy first, note it and proceed—but prefer tidying
    - A clean workspace is a productive workspace

3.  **Spec-Driven Development (SDD)**: All new functionality begins with a specification. We use Gherkin (`.feature` files) to describe how a feature should behave from the user's perspective. These specs are human-readable, serve as living documentation, and form the foundation of our test suite.

4.  **Test-Driven Development (TDD)**: The specs are implemented as automated tests *before* the feature code is written. The development cycle is "Red, Green, Refactor":
    *   **Red**: Write a failing test that implements a single scenario from the spec.
    *   **Green**: Write the simplest possible production code to make the test pass.
    *   **Refactor**: Clean up the production and test code while keeping the test green.

## Agent/Developer Workflow

All contributions to `fabbro` must follow this process:

1.  **Create/Update a Spec File**: In the `specs/` directory, create or modify a `.feature` file that describes the desired functionality. Use clear, user-centric Gherkin syntax.
    *   *Example*: `specs/01_initialization.feature`

2.  **Implement the Failing Test**: Write the test code that executes the scenario defined in the spec. Run the test suite and confirm that it fails for the expected reason.

3.  **Write Production Code**: Implement the feature, focusing only on what is necessary to make the failing test pass.

4.  **Run Tests**: Run the test suite again and confirm that all tests now pass.

5.  **Refactor**: With passing tests as a safety net, refactor the code for clarity, efficiency, and adherence to style guidelines. Re-run tests to ensure nothing was broken.

6.  **Repeat**: Continue this cycle for all scenarios in the spec file. Once all scenarios for a feature are implemented, the feature is considered complete.

This structured approach ensures that `fabbro` is built on a solid foundation of clear specifications and comprehensive tests, making it robust and easy to maintain.

## Commit Workflow

**NEVER commit without explicit user approval.** Before running any `git add` or `git commit`:

1. Run `git status` and `git diff` to understand all changes
2. **Check if documentation needs updating:**
   - New CLI commands → update README.md usage section
   - New keybindings → update docs/keybindings.md
   - Changed behavior → update relevant spec files (@planned → @implemented)
3. Present a clear commit plan to the user:
   ```
   I plan to create [N] commit(s):

   Commit 1: [type]: [message]
   - file1.ext
   - file2.ext

   Shall I proceed?
   ```
4. Wait for user confirmation before executing
5. Use `git add` with specific files (avoid `-A` or `.`)

See `.agents/commands/commit.md` for the full commit process.

## Conventional Commits

All commits MUST follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Commit Types

| Type | Description |
|------|-------------|
| `feat:` | New feature for the user |
| `fix:` | Bug fix |
| `refactor:` | Code restructuring (Tidy First commits) |
| `test:` | Adding or updating tests |
| `docs:` | Documentation changes |
| `chore:` | Build, CI, tooling changes |
| `style:` | Formatting, whitespace (no code change) |

### Examples

```bash
# Tidy First refactoring (always separate commits)
refactor: extract FEM parser into dedicated package
refactor: rename Session to ReviewSession for clarity

# Feature implementation
feat(tui): add Helix-style SPC command palette
feat(cli): implement fabbro init command

# Bug fixes
fix(fem): handle unclosed annotation markers gracefully

# Tests
test(init): add scenarios for idempotent initialization

# Documentation
docs: add FEM syntax reference to README
```

### Rules

1. **Tidyings get `refactor:` prefix** - Always separate from feature commits
2. **One logical change per commit** - Atomic, focused commits
3. **Imperative mood** - "Add feature" not "Added feature"
4. **No period at end** of subject line
5. **72 character limit** on subject line

## Landing the Plane (Session Completion)

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   bd sync
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds


# Task Tracking with Beads

Use `bd` for task tracking. Issues persist across sessions and sync with git.

## Essential Commands

```bash
bd ready                    # Show unblocked work
bd list                     # All issues
bd show <id>                # Issue details with dependencies
bd update <id> --status=in_progress  # Claim work
bd close <id>               # Mark complete
bd sync                     # Sync with git remote
```

## Subagent Coordination

When implementing plans with multiple phases, use the Amp `Task` tool to spawn subagents:

### Sequential Phases (with dependencies)
For phases that depend on each other (Phase 2 depends on Phase 1):
- Work sequentially in the main agent
- Complete and close each beads issue before starting the next
- Use `bd ready` to see what's unblocked

### Parallel Work (independent tasks)
For independent work within a phase:
- Spawn parallel subagents using Amp's `Task` tool
- Each subagent should work on a distinct file/component
- Never have multiple subagents edit the same file

### Subagent Best Practices

1. **Include full context** in the Task prompt:
   - Reference the plan file path
   - Specify which phase/section to implement
   - Include the beads issue ID to update
   - Specify success criteria from the plan

2. **Example subagent invocation:**
   ```
   Task: Implement Phase 3 session creation
   
   Plan: plans/2026-01-11-tracer-bullet.md (Phase 3)
   Issue: fabbro-wwh
   
   Requirements:
   - Create internal/session/session.go
   - Implement Session struct and Create/Load functions
   - Write tests first (TDD)
   - Run `go test ./...` to verify
   
   When complete:
   - Run `bd close fabbro-wwh`
   - Report what was created
   ```

3. **Handoff between subagents:**
   - Subagent closes its beads issue when done
   - Parent agent runs `bd ready` to see newly unblocked work
   - Next subagent picks up the next phase

## Plan-to-Issues Workflow

When a new plan is approved:

1. **Create issues for each phase:**
   ```bash
   bd create --title="Phase 1: Setup" --type=task
   bd create --title="Phase 2: Init command" --type=task
   # ... etc
   ```

2. **Add dependencies:**
   ```bash
   bd dep add <phase-2-id> <phase-1-id>  # Phase 2 depends on Phase 1
   ```

3. **Start implementation:**
   ```bash
   bd ready  # Shows Phase 1 (only unblocked item)
   ```

<!-- BEGIN BEADS INTEGRATION -->
## Issue Tracking with bd (beads)

**IMPORTANT**: This project uses **bd (beads)** for ALL issue tracking. Do NOT use markdown TODOs, task lists, or other tracking methods.

### Why bd?

- Dependency-aware: Track blockers and relationships between issues
- Git-friendly: issues.jsonl is committed to git (the committed export; the live per-machine DB is the store)
- Agent-optimized: JSON output, ready work detection, discovered-from links
- Prevents duplicate tracking systems and confusion

### Quick Start

**Check for ready work:**

```bash
bd ready --json
```

**Create new issues:**

```bash
bd create "Issue title" --description="Detailed context" -t bug|feature|task -p 0-4 --json
bd create "Issue title" --description="What this issue is about" -p 1 --deps discovered-from:bd-123 --json
```

**Claim and update:**

```bash
bd update <id> --claim --json
bd update bd-42 --priority 1 --json
```

**Complete work:**

```bash
bd close bd-42 --reason "Completed" --json
```

### Issue Types

- `bug` - Something broken
- `feature` - New functionality
- `task` - Work item (tests, docs, refactoring)
- `epic` - Large feature with subtasks
- `chore` - Maintenance (dependencies, tooling)

### Priorities

- `0` - Critical (security, data loss, broken builds)
- `1` - High (major features, important bugs)
- `2` - Medium (default, nice-to-have)
- `3` - Low (polish, optimization)
- `4` - Backlog (future ideas)

### Workflow for AI Agents

1. **Check ready work**: `bd ready` shows unblocked issues
2. **Claim your task atomically**: `bd update <id> --claim`
3. **Work on it**: Implement, test, document
4. **Discover new work?** Create linked issue:
   - `bd create "Found bug" --description="Details about what was found" -p 1 --deps discovered-from:<parent-id>`
5. **Complete**: `bd close <id> --reason "Done"`

### Auto-Sync

bd runs embedded (`no-db: true`):
- No manual export/import needed!

### Important Rules

- ✅ Use bd for ALL task tracking
- ✅ Always use `--json` flag for programmatic use
- ✅ Link discovered work with `discovered-from` dependencies
- ✅ Check `bd ready` before asking "what should I work on?"
- ❌ Do NOT create markdown TODO lists
- ❌ Do NOT use external issue trackers
- ❌ Do NOT duplicate tracking systems

For more details, see README.md and docs/QUICKSTART.md.

## Landing the Plane (Session Completion)

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   bd sync
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds

<!-- END BEADS INTEGRATION -->

## Git & Workflow Discipline

- **Never use `git add -A`** — always stage specific files with explicit paths
- **Per-ticket pipeline**: always follow `TDD → ro5u → fix → commit → next ticket`
