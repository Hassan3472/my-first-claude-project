# CLAUDE.md — Master Project Instructions

## :file_folder: Project Structure

```text
your-project/
├── CLAUDE.md                    # Team instructions (committed to git)
├── CLAUDE.local.md             # Personal overrides (gitignored)
├── SPEC.md                     # What we're building — requirements, scope, decisions
├── PLAN.md                     # How we're building it — tasks, phases, milestones
├── PROGRESS.md                 # What's done, in progress, blocked
├── MEMORY.md                   # Persistent context — decisions, gotchas, learnings
├── skills.sh                   # Auto-fetch missing skills from repos
└── .claude/
    ├── settings.json           # Permissions + config (committed to git)
    ├── settings.local.json     # Personal permissions (gitignored)
    ├── commands/               # Custom slash commands
    │   ├── review.md           # Instructs Claude to do a code review
    │   ├── fix-issue.md        # Takes an issue and applies a fix
    │   └── deploy.md           # Runs deployment steps
    ├── rules/                  # Modular instruction files
    │   ├── code-style.md       # Enforces formatting, naming, style conventions
    │   ├── testing.md          # Defines how tests should be written
    │   └── api-conventions.md  # Sets rules for API design patterns
    ├── skills/                 # Auto-invoked workflows
    │   ├── security-review/    # Deep security audit workflow
    │   └── deploy/             # Structured deployment checklist workflow
    └── agents/                 # Subagent personas — isolated context
        ├── code-reviewer.md    # Focused purely on reviewing code
        └── security-auditor.md # Specialized in security analysis
```

---

## :brain: Session Start Checklist

At the beginning of every session, automatically:

1. Read `MEMORY.md` — load persistent context, past decisions, known gotchas
2. Read `PROGRESS.md` — understand current state, what's done, what's blocked
3. Read `PLAN.md` — know the current phase and priorities
4. Read `SPEC.md` — confirm scope and requirements before acting

---

## :repeat: Skill Fetch Pipeline (every task)

```text
Task received
    ↓
1. EVALUATE → What skills does this task need?
    ↓
2. CHECK → Are they already in .claude/skills/?
    ↓
3. FETCH → If missing, pull in this order:
    a. Run skills.sh (local curated imports)
    b. https://github.com/sickn33/antigravity-awesome-skills
    c. https://github.com/affaan-m/everything-claude-code
    ↓
4. USE → Load only 1–3 most relevant skills (token-efficient), then execute
```

---

## :zap: Token Optimization — Ask Before Every Task

Before starting any task, always ask:

> "Would you like token optimization for this task?
> - **Yes** → Load max 1–3 skills, compress context, skip verbose reasoning, concise output
> - **No** → Load all relevant skills, full reasoning, detailed output"

Wait for user response before proceeding. Default to **Yes** if no preference is given.

---

## :page_facing_up: File Responsibilities

### SPEC.md
- Requirements, constraints, out-of-scope decisions
- Key design choices and rationale
- Never modified mid-task without user confirmation

### PLAN.md
- Phases, task breakdown, dependencies
- Current sprint priorities and next steps
- Updated when scope or priorities change

### PROGRESS.md
- :white_check_mark: Done / :arrows_counterclockwise: In progress / :x: Blocked
- Claude updates this after every meaningful task automatically

### MEMORY.md
- Cross-session persistent context
- Environment quirks, past mistakes to avoid, key architectural decisions
- Claude appends to this whenever something important is learned

---

## :file_folder: File Color Conventions

- :large_green_circle: **Green** = committed to git (shared with team)
- :large_orange_circle: **Orange** = gitignored (personal only)
- :large_purple_circle: **Purple** = auto-invoked by Claude
- :pink_heart: **Pink** = isolated subagent context

---

## :robot_face: Behavior Rules

- Always read `MEMORY.md` before any task — never repeat past mistakes
- Always update `PROGRESS.md` after completing or partially completing a task
- Never modify `SPEC.md` without explicit user approval
- When blocked, write the blocker to `PROGRESS.md` and ask the user
- When something important is learned mid-task, append it to `MEMORY.md`
- Never load more than 3 skills at once unless user says token optimization is off
- Fetch missing skills from GitHub repos before asking user for manual input