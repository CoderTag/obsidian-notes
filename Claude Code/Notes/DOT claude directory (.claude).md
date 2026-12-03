- .claude directory is Claude Code's local configuration directory. 
- It controls how Claude behaves - either for a specific project or across all projects on your machine
- It stores all config related info - skills, custom slash commands, sub-agents etc.
- Project Level .claude/ - scoped to one project, commited to the repo (e.g github), shared with team
- Global/User-level ~/.claude - scoped to your machine applies to every project, personal to you



```
❯ tree .claude

.claude

	├── agents
	│   └── code-reviewer.md
	├── CLAUDE.md
	├── commands
	│   ├── fix-issue.md
	│   └── review.md
	├── rules
	├── settings.json
	├── settings.local.json
	└── skills
```


# Types of CLAUDE.md

- Type depends on where it is located

### Type-1: Project Root Directory

**Project Root:** `~/project/CLAUDE.md`

**Creation:** Generated using the `/init` command in Claude Code.

### Type-2: Inside .claude folder within Project

**Location:** `~/project/.claude/CLAUDE.md`

**Note:** Type 1 (`project/CLAUDE.md`) and Type 2 (`project/.claude/CLAUDE.md`) are functionally equivalent. Choose whichever structure you prefer.

### Type-3: Local (Personal, Gitignored) instructions

**Location:** `~/project/CLAUDE.local.md`

Claude Code loads this file alongside the main `CLAUDE.md`. It is automatically Git-ignored, allowing you to maintain personal instructions without sharing them through the repository.

### Type-4: Global (User-Level Configuration)

**Location:** `~/.claude/CLAUDE.md`

Defines user-level instructions that apply globally across all projects, including coding conventions, preferred tools, and general working preferences.

**Note:** Unlike project-specific `CLAUDE.md` files, this file is shared across all Claude Code projects.

### Type-5: Using CLAUDE.md Files in Subdirectories
~/project/some/folder/CLAUDE.md

Claude Code searches for `CLAUDE.md` and `CLAUDE.local.md` files starting from the current working directory and moving upward through the parent directories to the root (`/`).

This is particularly useful for large projects with multiple components. Instead of maintaining a single, large `CLAUDE.md` file at the project root, you can organize instructions into separate files within their respective directories.

For example:

- **Frontend:** `~/project/frontend/CLAUDE.md`
- **Backend:** `~/project/backend/CLAUDE.md`

When Claude Code works within the backend directory, it can use the backend-specific instructions along with any applicable parent-level instructions. Similarly, frontend-specific instructions apply when working within the frontend directory.

This approach keeps instructions **modular, organized, and relevant to each component**.

**Note:** Claude Code does not automatically load `CLAUDE.md` files located in subdirectories into its initial context window. These files are loaded dynamically when Claude accesses files within their respective directories.


