- LLMs don't have memory
- Claude Code i.e based on LLM, can't remember things from prev sessions
- Need to repeat instructions across sessions
- Repeating instructions is cumbersome & error prone
- Leads to inconsistent code generation

The CLAUDE.md file is a special project-level instruction file used by Claude Code to guide how it behaves while working on your codebase. Think of it as a persistent system prompt for your project.

Instead of repeatedly telling Claude:
how your project is structured
coding conventions
how to run/build/test
what tools to use

We put all of that into Claude.md, and Claude automatically uses it as context every time.

## How to create CLAUDE.md

Options-1: **Manually**
- Create a file name CLAUDE.md (all CAPITAL LETTERS)
- Mention detail about your project in that file

Options-2: using **/init** 

| Situation                                        | Why /init helps                                       |
| ------------------------------------------------ | ----------------------------------------------------- |
| Onboarding an existing codebase you didn't write | Faster than reading everything yourself               |
| Large repos with many files                      | Claude can spot patterns you might forget to document |
| You are new to CLAUDE.md                         | Good way to see what the format looks like            |
| Quick prototypes                                 | Don't want to invest time writing docs                |

##### How /init works?
 - Triggers an internal agent that takes over the scanning and writing task
 - Agent scans high signal config files first - package.json, requirement.txt, Makefile, README.md
 - Reads directory tree structure
 - Infers tech stack, folder layout, and naming conventions
 -  Writes a CLAUDE.md to the project root with the inferred context
 - The generated CLAUDE.md is roughly 30% useful
 - The remaining 70% - workflows, constraints, what to avoid, deployment targets, naming conventions - we have to write


## Content of CLAUDE.md

##### Project Context
- Short description of the project so Claude immediately understands what it is building or modifying

Example:
This is a FastAPI backend for a health-tracking application that stores patient BMI records and exposed CRUD APIs.

##### Architecture
- Explain how the codebase is structured and where things belong

Example:
- Routes live in 'routers/'
- Business logic lives in 'services/'
- Schemas live in 'schemas/'
- Persistence logic lives in 'repository/'

##### Code Style
This section tells Claude how code should look and what conventions to follow

Example:
- Use Python type hints everywhere
- Prefer Pydantic models for request and response schemas
- Keep functions small and focused

##### Preferred Libraries
Constrains what tools/frameworks should be used

Example:
- Use FastAPI for APIs
- Use Pydantic for validation
- Use SQLAlchemy for ORM
- Do not introduce new dependencies unless necessary

##### Commands
Lists exact commands for running, testing, and maintaining the project

Example:
- Install dependencies: pip install -r requirements.txt
- Run dev server: uvicorn main:app --reload
- Run tests:pytest

##### Critical Rules
Highlights critical warning, edge cases, and things to avoid

Example:
- Do not modify 'database.py' unless absolutely necessary
- Patient IDs are provided by the client, do not auto-generate UUIDs


References:
- [[Claude Code/Reference/CLAUDE.md|CLAUDE.md]]
- [[Token Efficient CLAUDE.md]]



## 4 Ground Rules for Token Management in `CLAUDE.md`

##### 1. Keep it Lean (Under 500 Tokens)

Do not treat `CLAUDE.md` like a documentation wiki. Avoid copy-pasting API specs, long design logs, or meeting notes. Strip out self-evident rules like "write clean code" or default styling instructions that Claude already knows natively. **Keep it strictly as a brief look-up card** for project commands and structural constraints.
[1 - kdnuggets - 7 practical ways to reduce token usage](https://www.kdnuggets.com/7-practical-ways-to-reduce-claude-code-token-usage)
[2- code.claude.com- best-practices](https://code.claude.com/docs/en/best-practices)]

##### 2. Provide Exact Testing and Build Commands

Claude Code spends a massive amount of tokens attempting to guess how to run your environment (e.g., trying `npm test`, then `yarn test`, then failing, then reading file structures to find `package.json`). By listing the **exact test commands** directly in `CLAUDE.md`, you prevent Claude from executing exploratory loops that drain your limits.
[[1](https://code.claude.com/docs/en/best-practices)]
[[2](https://www.reddit.com/r/ClaudeAI/comments/1r6buxo/how_do_you_guys_keep_token_consumption_down_in/)]

##### 3. Enforce "Quiet" Command Rules

Test automation execution outputs can be huge (hundreds of lines of logs for a single test failure). When Claude executes a command in the terminal CLI, **the entire terminal output gets permanently added to the session context**.
[[1](https://claude.com/blog/maximizing-the-value-of-your-claude-code-sessions)]

- Explicitly tell Claude in your instructions to use quiet flags (e.g., `npx playwright test --reporter=line` or piping into specific `grep` filters) so it doesn't ingest thousands of irrelevant lines of log history.
- [[1](https://mydataschool.com/blog/how-to-save-tokens/)]
- [[2](https://claude.com/blog/maximizing-the-value-of-your-claude-code-sessions)]

##### 4. Path-Scoped Rules (`.claude/rules/`)

If you have massive, highly detailed instructions for a specific part of your framework (e.g., a complex set of rules for how your custom AI prompt-generation logic must look), do not put them in `CLAUDE.md`. Instead, move them to path-scoped rules inside a `.claude/rules/` directory. Claude will only read those rules when working inside that specific folder, keeping your global context small.
[[1](https://www.buildcamp.io/guides/the-ultimate-guide-to-claudemd)]
[[2](https://www.firecrawl.dev/blog/claude-code-token-efficiency)]

---

##### Pro-Tips for Your Terminal Session Context

While `CLAUDE.md` protects your session startup, use these built-in interactive CLI tools to manage your token window dynamically as you code:

- **`@file-name` Mentioning:** Instead of asking Claude to "look at the API router file" (which forces it to use search tools and token-heavy directory reading), explicitly type `@src/api/router.ts` in your prompt. This attaches the file directly and cleanly.
[[1](https://code.claude.com/docs/en/best-practices)]
[[2](https://claude.com/blog/maximizing-the-value-of-your-claude-code-sessions)]

- **`/compact` Proactively:** After you finish a chunk of framework development (like completing a custom test reporter), type `/compact` in the CLI. This collapses the long conversational history into a tight summary, clearing out thousands of tokens. 
[[[1](https://levelup.gitconnected.com/stop-burning-tokens-a-developers-guide-to-claude-ai-token-optimization-4c70c7c52ffb)
[[2](https://claude.com/blog/maximizing-the-value-of-your-claude-code-sessions)]

- **`/clear` Frequently:** Once a feature is done and working, run `/clear` to wipe the slate entirely and start a fresh context for the next task.
[[[1](https://www.mindstudio.ai/blog/how-to-manage-claude-code-token-usage)]
[[2](https://claude.com/blog/maximizing-the-value-of-your-claude-code-sessions)]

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

This is especially convenient in large repo. Say you are working on a big project, where frontend, db related codes, backend all within the same folder. In such cases writing the CLAUDE.md file 
to cover all aspects, make it pretty big file. So one approach here could be - 
- create one CLAUDE.md file in the project root directory
- create individual CLAUDE.md file under DB directory, frontend directory etc.
- But CLAUDE.md present under root folder will only be loaded across sessions. 
- CLAUDE.md present in subfolder will only be loaded when claude code start working in that subfolder.

##### Good Practices to Create CLAUDE.md
- Start with /init, then prune aggressively what is not required
- Commit it to git
- Only put universally applicable things in it
- We can put IMPORTANT after a line, to instruct claude to consider this line always.
- Use emphasis sparingly for critical rules (If everything is **IMPORTANT**, nothing is )
- Keep it short - **under 200 lines**
- As instruction count increases, instruction-following quality decreases uniformly
- Rule - Would removing this line, cause Claude to make mistakes? If not - delete it.

##### What if your CLAUDE.md file become larger than 200 lines.

```
# CLAUDE.md
## Code Style
... 20 lines ...
## Testing Style
.. 20 lines ..
## Security Style
.. 20 lines ..
## API conventions
.. 20 lines ..
```

**Options-1:** Break into small files under rules directory.

```
.claude/rules
code-style.md
testing.md
security.md
api-conventions.md
```

**Pros:**
- Files under rules will not be loaded by default. Those file will be loaded by need basis. CLaude is intelligent enough to know when to load which file.
- Easy to maintain.

**Options-2:** Use @ imports to reference external docs

```
## API Conventions
See @doc/api-guideline.md

## Git Workflow
See @docs/Contributing.md
```

**Options-3:** Create separate CLAUDE.md file in subfolders.(mentioned above)

**Note**: 
- Treat CLAUDE.md like a living document. Build it organically, not upfront.
- If claude is making some repetitive mistake, correct once, then codify it (put it in CLAUDE.md file)
- Audit periodically - instruction drift

