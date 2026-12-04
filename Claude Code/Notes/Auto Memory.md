## 1. What is Auto Memory?

**Auto Memory** is a persistent storage mechanism in Claude Code that allows Claude to remember important project information, coding patterns, preferences, and insights across multiple sessions.

As Claude works on your project, it can automatically identify and save useful information in memory files, reducing the need to repeat instructions in future sessions.

### Key Features

1. **Persistent Knowledge:** Retains important information across Claude Code sessions.
2. **Automatic Learning:** Claude can identify and save useful project-specific patterns, conventions, and decisions.
3. **Context Retention:** Helps Claude understand previously established requirements without repeated explanations.
4. **Project-Specific Memory:** Maintains separate memory directories for different projects.
5. **User-Controlled Memory:** Users can explicitly instruct Claude to save, update, or remove information.

### Example

Suppose Claude discovers that your application uses **INR instead of USD**. 
Claude can save this information in its Auto Memory:

In future sessions, Claude can reference this information without requiring you to repeat the same instruction.

---

## 2. Where is Auto Memory Stored?

Claude Code stores project-specific Auto Memory in a directory similar to:

`~/.claude/projects/<project-name>/memory/`

The primary memory file is:

MEMORY.md

### Example Directory Structure


```
~/.claude/

└── projects/

    └── <project-name>/

        └── memory/

            ├── MEMORY.md

            ├── architecture.md

            ├── conventions.md

            └── debugging.md

```



**Note:** The actual project directory name is derived from the project's path and may differ from its folder name.

### How Memory Files Work

- **MEMORY.md:** Acts as the main entry point for Auto Memory.
- **Additional Markdown Files:** Store detailed information about architecture, conventions, debugging, or other topics.
- **Automatic Loading:** Claude loads the first 200 lines of `MEMORY.md` at the beginning of a session.
- **On-Demand Reading:** Claude can read additional memory files when relevant.

**Best Practice:** Keep `MEMORY.md` concise and use separate Markdown files for detailed information.

---

## 3. Auto Memory vs. CLAUDE.md

Both files help Claude retain context, but they serve different purposes.

| Feature               | CLAUDE.md                                                | MEMORY.md                                               |
| --------------------- | -------------------------------------------------------- | ------------------------------------------------------- |
| **Purpose**           | Defines project instructions and development rules       | Stores learned information and insights                 |
| **Maintained By**     | Primarily the user or development team                   | Primarily Claude, with user guidance                    |
| **Content**           | Coding standards, architecture rules, project guidelines | Discoveries, patterns, preferences, and lessons learned |
| **Persistence**       | Available across sessions                                | Available across sessions                               |
| **Automatic Loading** | Loaded according to Claude Code's instruction-file rules | First 200 lines loaded automatically                    |
| **Typical Use**       | Instructions Claude should follow                        | Information Claude should remember                      |

### Example

**CLAUDE.md**

```
# CLAUDE.md

## Project overview

Spendly is a lightweight personal expense tracker built with Flask and SQLite.

---

## Architecture

spendly/
├── app.py              # All routes — single file, no blueprints
├── database/
│   └── db.py           # SQLite helpers: get_db(), init_db(), seed_db()
├── templates/
│   ├── base.html       # Shared layout — all templates must extend this
│   └── *.html          # One template per page
├── static/
│   ├── css/
│   │   ├── style.css       # Global styles
│   │   └── landing.css     # Landing-page-only styles
│   └── js/
│       └── main.js         # Vanilla JS only
└── requirements.txt

**Where things belong:**

- New routes → `app.py` only, no blueprints
- DB logic → `database/db.py` only, never inline in routes
- New pages → new `.html` file extending `base.html`
- Page-specific styles → new `.css` file, not inline `<style>` tags

---

## Code style

- Python: PEP 8, snake_case for all variables and functions
- Templates: Jinja2 with `url_for()` for every internal link — never hardcode URLs
- Route functions: one responsibility only — fetch data, render template, done
- DB queries: always use parameterized queries (`?` placeholders) — never f-strings in SQL
- Error handling: use `abort()` for HTTP errors, not bare `return "error string"`

---

## Tech constraints

- **Flask only** — no FastAPI, no Django, no other web frameworks
- **SQLite only** — no PostgreSQL, no SQLAlchemy ORM, no external DB
- **Vanilla JS only** — no React, no jQuery, no npm packages
- **No new pip packages** — work within `requirements.txt` as-is unless explicitly told otherwise
- Python 3.10+ assumed — f-strings and `match` statements are fine

---

## Commands

- **Run app**: `python app.py` (runs on port 5001, debug mode on)
- **Install dependencies**: `uv sync` (preferred; creates `.venv/`) or `pip install -r requirements.txt`
- **Run app via uv**: `uv run python app.py` (no activation needed); otherwise `source .venv/bin/activate`
- **Run tests**: `pytest` (uses `pytest-flask`; no `tests/` directory exists yet)
- **Run a single test**: `pytest <path_to_test_file>::<test_name>`

---

## Implemented vs stub routes

| Route                         | Status                                   |
| ----------------------------- | ---------------------------------------- |
| `GET /`                     | Implemented — renders `landing.html`  |
| `GET /register`             | Implemented — renders `register.html` |
| `GET /login`                | Implemented — renders `login.html`    |
| `GET /logout`               | Stub — Step 3                           |
| `GET /profile`              | Stub — Step 4                           |
| `GET /expenses/add`         | Stub — Step 7                           |
| `GET /expenses/<id>/edit`   | Stub — Step 8                           |
| `GET /expenses/<id>/delete` | Stub — Step 9                           |

**Do not implement a stub route unless the active task explicitly targets that step.**

---

## Warnings and things to avoid

- **Never use raw string returns for stub routes** once a step is implemented — always render a template
- **Never hardcode URLs** in templates — always use `url_for()`
- **Never put DB logic in route functions** — it belongs in `database/db.py`
- **Never install new packages** mid-feature without flagging it — keep `requirements.txt` in sync
- **Never use JS frameworks** — the frontend is intentionally vanilla
- **`database/db.py` is currently empty** — do not assume helpers exist until the step that implements them
- **FK enforcement is manual** — SQLite foreign keys are off by default; `get_db()` must run `PRAGMA foreign_keys = ON` on every connection
- The app runs on **port 5001**, not the Flask default 5000 — don't change this

---

## Project context

This is a learning project for building a Flask expense tracker step-by-step. Many pieces are intentionally
unfinished placeholders (e.g. `database/db.py` is an empty stub with comments describing what to implement in
"Step 1", and routes in `app.py` like `/logout`, `/profile`, `/expenses/add`, `/expenses/<id>/edit`, and
`/expenses/<id>/delete` return literal "coming in Step N" strings). When asked to implement one of these steps,
follow the guidance already left in comments rather than redesigning the intended structure.

## Architecture

- `app.py`: Flask app instance and all route definitions (both implemented pages and the placeholder routes
  awaiting implementation).
- `database/db.py`: Intended to hold SQLite connection/init logic — `get_db()` (connection with `row_factory`
  and foreign keys enabled), `init_db()` (create tables with `CREATE TABLE IF NOT EXISTS`), and `seed_db()`
  (insert sample dev data). Not yet implemented.
- `templates/`: Jinja templates, extending `base.html`. Currently: `landing.html`, `login.html`, `register.html`,
  `terms.html`, `privacy.html`.
- `static/css/style.css` and `static/js/main.js`: Frontend styling and logic (JS file currently empty).
- `pyproject.toml` / `uv.lock` / `requirements.txt`: Dependency management. Keep `requirements.txt` in sync with
  `pyproject.toml` if editing dependencies, since both are present.

## Notes

- Python 3.10 (`.python-version`, `requires-python >=3.10`). The virtualenv is `.venv/` (created by `uv sync`, gitignored).
- The SQLite database file (`expense_tracker.db`) is gitignored — expect to create the DB fresh via
  `init_db()`/`seed_db()` rather than finding one checked in.
```

**MEMORY.md**
```
# MEMORY.md

- The application uses INR as its default currency.
- SQLite is the primary database.
- SQLAlchemy is not permitted.
- All SQL queries must use parameterized statements.
```

### Key Difference

- **CLAUDE.md tells Claude what to do and how to work.**
- **MEMORY.md helps Claude remember what it has learned.**

---

## 4. How to View or Edit Auto Memory

Use the following command during a Claude Code session:

/memory

This allows you to access memory-related settings and review or edit saved memory files.

You can also manually open and modify `MEMORY.md` using a text editor.

---

## 5. Can Users Manually Add Information to Auto Memory?

**Yes.** Users can explicitly instruct Claude to save important information in its memory.

Before ending a development session, instruct Claude:
```
> Review our conversation and update your memory files with important project decisions, architecture changes,coding conventions, and lessons learned.
```

---

## 6. Best Practices for Auto Memory

1. **Store Important Decisions:** Preserve architectural decisions, technical constraints, and project conventions.
2. **Keep Memory Concise:** Avoid storing unnecessary information or lengthy conversation summaries.
3. **Organize by Topic:** Use separate Markdown files for architecture, debugging, and coding conventions.
4. **Review Periodically:** Use `/memory` to verify that saved information remains accurate.
5. **Update After Major Changes:** Ask Claude to revise its memory when project requirements or architecture change.
6. **Avoid Sensitive Information:** Do not store passwords, API keys, or confidential credentials in memory files.
7. **Use CLAUDE.md for Mandatory Rules:** Keep essential instructions in `CLAUDE.md` rather than relying solely on Auto Memory.

---

## 7. Recommended Workflow

**Step 1: Start a Session**

claude

**Step 2: Work on Your Project**

Claude explores the codebase, implements features, and identifies relevant project information.

**Step 3: Update Memory**

Before ending the session:

Review today's work and update your auto memory

with important decisions, conventions, and learnings.

**Step 4: Review Saved Information**

/memory

**Step 5: Start a New Session**

When you start another session in the same project, Claude can load the relevant project instructions and Auto Memory.




 