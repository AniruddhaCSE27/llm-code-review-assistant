# AGENTS.md

This repository is a diff-aware GitHub pull request review system.

## Core Rules

- Review only changed lines from the pull request diff.
- Do not surface whole-file legacy issues outside the patch.
- Generic docstring, long-function, too-many-parameters, and deep-nesting findings must not survive final output.
- Generic readability, generic maintainability, praise, or "looks good" style comments must not appear as findings.
- Final output must remain grounded to exact changed new-file lines.

## Runtime Expectations

- CLI entrypoint: `python run.py --owner <owner> --repo <repo> --pr <number>`
- Streamlit entrypoint: `streamlit run streamlit_app.py`
- Both CLI and Streamlit must use the shared reviewer factory.
- The project must remain deployment-ready for Streamlit Community Cloud.

## Safety Checks

- Do not introduce hardcoded secrets or local-only paths.
- Keep tests passing.
- Keep the no-finding summary exact when no valid issues remain:
  `The pull request is focused and no significant issues were found in the changed lines.`
