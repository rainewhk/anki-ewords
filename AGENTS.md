# AI Agent Instructions for this Project

You are an expert AI software engineer. This repository uses **uv** by Astral for all Python package, environment, and tool management. Follow the guidelines below strictly.

## Core Rules

* **Never** use bare `python`, `pip`, `venv`, or `pytest`.
* **Always** prefix commands with `uv run` or use corresponding `uv` workflows.
* **Do not** manually edit lockfiles; use `uv` tracking commands instead.
* **Temporary helper scripts**: Any temporary Python scripts created for processing, validation, or migrations must be deleted before final submission.
* **Vocabulary Task Routing**: When asked to process, generate, deduplicate, or clean vocabulary files (`.txt` or `.csv`), strictly refer to and follow [.agents/skills/txt2csv/SKILL.md](file:///d:/Github/single/anki-ewords/.agents/skills/txt2csv/SKILL.md).
* **Continuous Reflection**: Reflect on vocabulary processing workflows, summarize learnings and method improvements, and update `SKILL.md` whenever new patterns, rules, or edge cases are discovered.

## Vocabulary & CSV Data Conventions

* **Encoding**: All generated/modified CSV files in `data/` must strictly use `utf-8-sig` encoding (with BOM) for proper display in Excel and Windows environments.
* **No Header Rows**: Vocabulary CSV files in `data/` must strictly contain no header rows.
* **Deduplication Logic**:
  * `main.py` automatically skips words already present in any existing CSV files within the target folder (excluding the target output CSV itself) and skips duplicates within the input text file (case-insensitive).
  * When deduplicating numeric CSV files (`1.csv`..`N.csv`), sort files by integer numerical order and preserve only the first occurrence of each word in lower-numbered CSVs.

## Build and Environment Setup

### 1. Initialize & Synchronize Dependencies

To set up or sync the virtual environment with the `pyproject.toml` and `uv.lock` requirements, run:

```bash
uv sync
```

### 2. Adding Dependencies

* Add a standard project dependency:

  ```bash
  uv add <package_name>
  ```

* Add a development-only dependency (e.g., test or lint utilities):

  ```bash
  uv add --dev <package_name>
  ```

### 3. Removing Dependencies

```bash
uv remove <package_name>
```

## Running the Application

Always run scripts or entrypoints inside the managed `uv` environment:

* Run the main interactive CLI:

  ```bash
  uv run python main.py
  ```

* Generate CSV from a raw text file using `process_file_raw`:

  ```bash
  uv run python -c "from main import process_file_raw; process_file_raw('./data/困难词库/7.txt')"
  ```

* Run a single, self-contained inline script with dynamic requirements:

  ```bash
  uv run script.py
  ```
  *(Remember to delete any temporary helper/validation scripts before finishing!)*

## Quality Assurance & Testing

### Code Quality (Linting & Formatting)

We use Ruff for linting and code style consistency. Run and fix issues via:

```bash
uv run ruff check --fix
uv run ruff format
```

### Running Tests

Execute unit and integration test suites via pytest wrapped in the `uv` environment:

```bash
uv run pytest
```

## Project Structure Conventions

* `main.py`: Entrypoint for vocabulary processing CLI and `process_file_raw` helper.
* `utils/`: Utilities including `youdao.py` for dictionary data fetching and SQLite caching (`data/youdaio_cache.db`).
* `data/`: Vocabulary datasets, text sources (e.g., `data/困难词库/`), and generated CSVs.
* `.agents/skills/txt2csv/`: Detailed skill instructions for converting and cleaning vocabulary files.
* `uv.lock`: Explicit lockfile for project dependencies.
