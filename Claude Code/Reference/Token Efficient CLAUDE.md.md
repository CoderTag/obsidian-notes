# Project Name: Self-Healing Automation Framework

## Tech Stack
- Language: Python 3.11+ (strict type hinting)
- Core Automation: Playwright Python (Async API)
- Test Runner: pytest
- Self-Heal Layer: Custom agent utilizing langchain-core + Anthropic API

## Architecture & File Structure
- Test Specs: `tests/` (e.g., `tests/test_login.py`)
- Core Framework & Healing Logic: `src/framework/`
- Custom Page Objects: `src/pages/`
- Active DOM Snapshots / Healing Logs: `outputs/healing/`

## Essential CLI Commands
- Run all tests: `pytest -q`
- Run single test file: `pytest <file_path> -q`
- Run test with specific keyword: `pytest -k <keyword> -q`
- View last healing report: `cat outputs/healing/latest_heal.json`

## Behavioral & Token-Saving Constraints
- **Quiet Mode Only:** Always append `-q` or `--tb=short` to `pytest` commands. Never allow full tracebacks or multi-page HTML test reports to dump into the session history.
- **Isolate Healing Cycles:** When debugging a self-healing failure, execute *only* the affected test case. Do not let the self-healing algorithm trigger across the entire test suite during a chat session.
- **Mock LLM Tokens:** When editing framework core logic (`src/framework/`), do not run live E2E tests that make real external Anthropic API calls unless explicitly instructed. Use existing test mocks.
- **No Verbosity:** Provide code blocks and brief issue root-causes. Skip high-level tutorials on how Python async or Playwright locators work.
