# LLM Code Review Assistant

A production-grade, diff-aware GitHub pull request reviewer that combines deterministic code analysis with LLM reasoning to surface only high-signal findings tied to changed lines.

Canonical project root: `C:\python\llm-code-review-assistant`

## Overview

- Reviews GitHub pull requests by `owner`, `repo`, and `pr`
- Restricts findings to actual changed new-file lines
- Rejects unchanged context-line findings inside diff hunks
- Filters low-signal output such as docstrings, long functions, deep nesting, readability, generic maintainability, and praise/noise findings
- Provides both CLI and Streamlit interfaces backed by the same reviewer factory
- Produces terminal, Markdown, and JSON output
- Feels closer to a real engineering assistant than a prompt wrapper

## Architecture

```text
CLI / Streamlit
      |
      v
Shared Reviewer Factory
      |
      v
GitHub Client -> Diff Parser -> AST Analyzer -> Rule Engine -> LLM Review Engine
                                                            |
                                                            v
                                                Final Diff-Aware Validation
                                                            |
                                                            v
                                               Markdown / JSON / Streamlit
```

Key design points:

- The diff parser tracks exact added-line positions.
- Deterministic analysis is limited to high-signal checks.
- The final review stage revalidates every finding against changed files and exact changed lines.
- If no valid findings remain, the final summary is:
  `The pull request is focused and no significant issues were found in the changed lines.`

## Features

- Strict diff-aware review
- Modular pipeline: diff parsing, AST analysis, rule engine, and LLM review
- Shared CLI and Streamlit runtime path
- Structured findings with severity, confidence, file, and line hint
- Empty-state handling for clean pull requests
- JSON and Markdown report output
- User-friendly configuration and runtime errors
- Streamlit Community Cloud deployment readiness

## Local Setup

1. Create a Python 3.10+ virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Copy `.env.example` to `.env`.
4. Set environment variables.

Required:

```env
OPENAI_API_KEY=your_openai_api_key
```

Recommended:

```env
GITHUB_TOKEN=your_github_token
OPENAI_MODEL=gpt-4.1-mini
GITHUB_API_BASE_URL=https://api.github.com
REQUEST_TIMEOUT_SECONDS=30
MAX_FILES_FOR_REVIEW=20
```

## CLI Usage

```bash
python run.py --owner psf --repo requests --pr 7315
```

Optional output files:

```bash
python run.py --owner psf --repo requests --pr 7315 --markdown-output review.md --json-output review.json
```

## Streamlit Usage

```bash
streamlit run streamlit_app.py
```

The UI supports:

- owner / repo / PR number input
- optional GitHub PR URL parsing
- loading spinner
- summary display
- findings display
- clean empty state
- JSON and Markdown downloads

## GitHub Optimization

Suggested repository description:

`Codex-style, diff-aware LLM code review assistant for GitHub pull requests with AST analysis, rule-based validation, and Streamlit deployment support.`

Suggested topics:

`ai`, `llm`, `code-review`, `pull-request`, `streamlit`, `python`, `openai`, `github`, `ast`, `developer-tools`

## Deployment: Streamlit Community Cloud

1. Push this repository to GitHub.
2. In Streamlit Community Cloud, create a new app from the repository.
3. Set the app entrypoint to `streamlit_app.py`.
4. Add secrets for:
   - `OPENAI_API_KEY`
   - `GITHUB_TOKEN`
   - `OPENAI_MODEL`
5. Optionally add:
   - `GITHUB_API_BASE_URL`
   - `REQUEST_TIMEOUT_SECONDS`
   - `MAX_FILES_FOR_REVIEW`
6. Deploy.

## Diff-Aware Behavior

Only changed lines are reviewed.

The system rejects:

- whole-file legacy issues outside the patch
- unchanged context-line findings inside diff hunks
- docstring findings
- long-function findings
- too-many-parameters findings
- deep-nesting findings
- generic readability or maintainability comments
- positive or non-issue observations such as "looks good" or "test added"

## Verification Commands

```bash
python -m pytest -q
python run.py --owner psf --repo requests --pr 7315
python -c "import streamlit_app; print('streamlit_app import ok')"
```
