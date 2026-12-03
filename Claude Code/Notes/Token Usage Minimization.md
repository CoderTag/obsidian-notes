# 1 -  .cloudignore

**.cloudignore**
```
# Python environment and dependencies
.venv/
venv/
env/
ENV/
build/
dist/
*.egg-info/

# Python caching and internal artifacts
__pycache__/
*.pyc
*.pyo
*.pyd
.pytest_cache/
.mypy_cache/
.ruff_cache/

# Test reports, screenshots, and heavy trace files
htmlcov/
.tox/
.coverage
coverage.xml
*.log
outputs/screenshots/
outputs/videos/
outputs/trace.zip

# Git internal data
.git/


```

##### Why this saves tokens:

- **`.venv/`**: A standard virtual environment contains thousands of external library files. If you ask Claude a broad question, it might accidentally crawl your entire virtual environment, completely draining your session tokens in a few seconds.
- **`outputs/`**: Playwright trace files (`trace.zip`), screenshots, and videos are massive binary blocks. Claude cannot read them, but it will waste tokens trying to process their names or file paths if they aren't ignored.

# 2 - The Optimized `pytest.ini` Configuration
To make sure `pytest` always stays quiet and compact when Claude Code runs your tests, add or update a `pytest.ini` file in your project root with these default flags:

```
[pytest]
# Restricts output verbosity natively so Claude reads minimal terminal text
addopts = -q --tb=short --disable-warnings

# Identifies test directories explicitly to save discovery tokens
testpaths = tests

# Filters out annoying external library deprecation warnings from cluttering terminal logs
filterwarnings =
    ignore::DeprecationWarning
```

##### How this works:

- **`--tb=short`**: If a test fails, Python will only print the exact line that failed, rather than the entire 50-line stack trace.
- **`--disable-warnings`**: Stops Python libraries from flooding the terminal with warnings about future updates, keeping the log output completely clean.

# 3 - How to "Trick" Claude Code into 90% Prompt Caching

Anthropic's backend automatically caches your context if your prompt history is long enough (typically over 1024 or 2048 tokens). The cache updates every time you send a message. If the underlying data hasn't changed, you get a 90% discount on those tokens.

To maximize this automatic caching for your test framework, follow these structural rules:

**Rule A:** Maintain a Static System Prompt (Via `CLAUDE.md`)

Since `CLAUDE.md` is read at the beginning of every interaction, keeping it **completely static** ensures it stays perfectly cached.

- **Do Not:** Put dynamic data like active test execution logs, timestamps, or changing error traces inside `CLAUDE.md`.
- **Do:** Keep it strictly for commands and tech stack. If `CLAUDE.md` never changes, Anthropic's backend will cache it immediately, meaning you rarely pay full price for it after the first turn.

**Rule B:** Order Your Prompts by Stability

When you pass multiple files or large chunks of data to Claude Code, always reference the **most stable files first** and the **frequently changing text last**.

- **Bad (Breaks Cache):**
    
    > "Here is the error log I just got: [50 lines of dynamic logs]. Please look at it and fix `@src/pages/base_page.py`."  
    > _(Putting the volatile error log first forces Claude to re-evaluate and re-cache everything that follows it)._
    
- **Good (Maximizes Cache):**
    
    > "Using the core design in `@src/pages/base_page.py`
    > 
    > , fix this specific error log: [50 lines of dynamic logs]."  
    > _(The base page file remains cached in the backend history, and only the small error log snippet at the tail end is processed as brand-new tokens)._
    

---