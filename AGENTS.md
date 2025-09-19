# Repository Guidelines

## Project Structure & Module Organization
- Root holds `README.md`; add planning docs under `docs/`.
- Keep code in `src/docing/` with reusable core modules in `core/`, agents in `agents/`, and pipeline graphs in `pipelines/`.
- Version prompts, schemas, and sample outputs inside `assets/` to separate content from code.
- Mirror this layout under `tests/` so every module ships with unit and integration coverage.
- Store non-secret configuration in `configs/*.yaml`; load credentials from environment variables.

## Build, Test, and Development Commands
- `python -m venv .venv && source .venv/bin/activate` spins up the local environment.
- `pip install -e .[dev]` (once `pyproject.toml` lands) installs runtime plus lint/test tooling.
- `pytest` runs the entire suite; `pytest tests/agents -k ingest` narrows to one flow.
- `ruff check src tests` and `ruff format` keep code style consistent.
- `python -m docing.cli run --pipeline sample_invoice` will execute a pipeline once the CLI scaffold exists; keep the example target updated.

## Coding Style & Naming Conventions
- Follow PEP 8 with 4-space indentation; snake_case functions, PascalCase classes, kebab-case prompt files.
- Require type hints and meaningful docstrings on public APIs; prefer dataclasses or Pydantic models for payload exchanges.
- Keep agent prompts declarative and namespaced (e.g., `assets/prompts/ingestion/v1.txt`).
- Run `ruff check` before committing to minimise review churn.

## Testing Guidelines
- Use `pytest` fixtures to stub LLM and storage calls; record reusable payloads under `tests/fixtures/`.
- Name tests `test_<module>_<behavior>` and cover failure-handling paths.
- Target ≥85% coverage; block merges when critical pipelines fall below the threshold.
- Capture long-running flows with VCR-style cassettes so CI runs remain deterministic.

## Commit & Pull Request Guidelines
- Write imperative, ≤72-character subjects (e.g., `Add ingestion agent skeleton`); elaborate in the body when needed.
- Group related work in single commits and reference issues with `#id`.
- PRs must describe problem, solution, and local verification (`pytest` output or screenshots for docs/UX changes).
- Request review from another agent developer for changes touching pipelines, prompts, or external integrations.
