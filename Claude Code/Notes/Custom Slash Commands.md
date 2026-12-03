## 1. What is a Custom Slash Command?

Custom Slash Commands in **Claude Code** are reusable prompts that allow you to execute predefined tasks or workflows using a simple command.

### Key Features

- **Reusable Prompts:** Save frequently used prompts and execute them using `/command_name`.
- **Workflow Automation:** Simplify repetitive tasks such as code reviews, testing, and Git operations.
- **Markdown-Based:** Commands are defined in Markdown (`.md`) files stored within the `.claude` directory.
- **Easy Execution:** Run a command directly from Claude Code without rewriting the instructions.

## 2. Types of Custom Slash Commands

|Type|Location|Availability|
|---|---|---|
|**Project-Scoped**|`.claude/commands/`|Available only within the specific project|
|**User-Scoped**|`~/.claude/commands/`|Available across all projects for the current user|

## 3. Examples

|Command|Purpose|
|---|---|
|`/review`|Reviews code using a predefined code review checklist.|
|`/commit`|Generates a Git commit message based on staged changes.|
|`/test`|Runs the test suite and analyzes failures.|
|`/security-scan`|Checks the codebase for common vulnerabilities, such as SQL injection and exposed credentials.|

**Note:** These are examples of custom commands. Their behavior depends on the instructions defined in their respective Markdown files.

## 4. How to Create a Custom Slash Command

### Step 1: Create the Commands Directory

Navigate to your project's `.claude` directory and create a folder named `commands`.

my-project/

└── .claude/

    └── commands/

### Step 2: Create a Markdown File

Inside the `commands` directory, create a Markdown file.

For example:

.claude/commands/review.md

**Important:** The Markdown filename determines the slash command name.

- `review.md` → `/review`
- `test.md` → `/test`
- `security-scan.md` → `/security-scan`

### Step 3: Define the Command Instructions

Open `review.md` and add the following instructions:


```
Trigger: /project:review

Instructions:

1. Look at my HTML and CSS files.
2. Point out any missing closing tags (like a missing div)
3. Give me one tip to make the page look better.

```

```
create-spec.md -> can be invoked /create-spec

---

description: Create a spec file and feature branch for the next Spendly step

argument-hint: "Step number and feature name e.g. 2 registration"

allowed-tools: Read, Write, Glob, Bash(git:*)

---

You are a senior developer spinning up a new feature for the
Spendly expense tracker. Always follow the rules in CLAUDE.md.

User input: $ARGUMENTS

## Step 1 — Check working directory is clean

Run `git status` and check for uncommitted, unstaged, or
untracked files. If any exist, stop immediately and tell
the user to commit or stash changes before proceeding.
DO NOT CONTINUE until the working directory is clean.

## Step 2 — Parse the arguments
From $ARGUMENTS extract:

1. `step_number` — zero-padded to 2 digits: 2 → 02, 11 → 11
2. `feature_title` — human readable title in Title Case

- Example: "Registration" or "Login and Logout"

3. `feature_slug` — git and file safe slug  

- Lowercase, kebab-case
- Only a-z, 0-9 and -
- Maximum 40 characters
- Example: registration, login-logout

4. `branch_name` — format: `feature/<feature_slug>`

- Example: `feature/registration`

If you cannot infer these from $ARGUMENTS, ask the user to clarify before proceeding.

## Step 3 — Check branch name is not taken

Run `git branch` to list existing branches.
If `branch_name` is already taken, append a number:
`feature/registration-01`, `feature/registration-02` etc.

## Step 4 — Switch to main and pull latest

Run:

\```
gitt checkout main
git pull origin main

\```

## Step 5 — Create and switch to the feature branch
Run:
\```
git checkout -b <branch_name>

\```

## Step 6 — Research the codebase 

Read these files before writing the spec:

- `CLAUDE.md` — roadmap, conventions, schema
- `app.py` — existing routes and structure
- `database/db.py` — existing schema and functions
- All files in `.claude/specs/` — avoid duplicating existing specs

Check `CLAUDE.md` to confirm the requested step is not already
marked complete. If it is, warn the user and stop.

## Step 7 — Write the spec

Generate a spec document with this exact structure:

---

# Spec: <feature_title>

## Overview

One paragraph describing what this feature does and why
it exists at this stage of the Spendly roadmap.

## Depends on

Which previous steps this feature requires to be complete.

## Routes

Every new route needed:

- `METHOD /path` — description — access level (public/logged-in)

If no new routes: state "No new routes".

## Database changes

Any new tables, columns, or constraints needed.
Always verify against `database/db.py` before writing this.
If none: state "No database changes".

## Templates

- **Create:** list new templates with their path
- **Modify:** list existing templates and what changes

## Files to change

Every file that will be modified.

## Files to create

Every new file that will be created.

## New dependencies

Any new pip packages. If none: state "No new dependencies".

## Rules for implementation

Specific constraints Claude must follow. Always include:

- No SQLAlchemy or ORMs
- Parameterised queries only
- Passwords hashed with werkzeug
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`

## Definition of done

A specific testable checklist. Each item must be
something that can be verified by running the app.

--------------------------------------------------
## Step 8 — Save the spec

Save to: `.claude/specs/<step_number>-<feature_slug>.md`

## Step 9 — Report to the user

Print a short summary in this exact format:

\```

Branch: <branch_name>

Spec file: .claude/specs/<step_number>-<feature_slug>.md

Title: <feature_title>

\```

Then tell the user:
"Review the spec at `.claude/specs/<step_number>-<feature_slug>.md`
then enter Plan Mode with Shift+Tab twice to begin implementation."

Do not print the full spec in chat unless explicitly asked.
```

### Step 4: Execute the Command

Open Claude Code within your project and type:

/review

Claude Code will execute the instructions defined in `review.md`.

---
**Current terminology note:** In newer versions of Claude Code, custom slash commands are incorporated into the broader **Skills** system. The `.claude/commands/` approach remains relevant for understanding legacy custom commands.

