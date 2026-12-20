---
name: python
description: Use when implementing or reviewing Python applications, command-line tools, packaging, typed data boundaries or their tests. Follow the project’s declared Python version and tooling.
---

# Python application development

Read the project’s instructions, `pyproject.toml`, lockfile, CI matrix and package layout. Check the supported Python range before choosing syntax, standard library features or dependencies. Use the existing runner, environment and type checker. A library supporting several interpreters needs coverage at the declared boundaries.

When available, consult the matching standalone skill for tool-specific work. Use `uv` for dependency resolution and environments, `ruff` for lint and formatting, and `ty` for type checking. Choose only the tools relevant to the project.

## Trace the public interface

Find the import, CLI entry point or serialized record that consumers actually use. Exercise it with a representative input before changing its behavior. Preserve return values, exit codes, standard output formats and supported schema versions. Keep diagnostics on standard error when standard output is a machine interface.

Keep parsing, filesystem access, subprocesses and network calls at explicit boundaries. Pass validated values to the domain logic. Catch the exception a caller can handle and chain a translated error with `raise … from exc`. Preserve useful context without including secrets or entire private records. Use context managers for resources and verify cleanup on cancellation or failure.

## Validate real inputs

- Distinguish a missing key, null, false, zero and an empty collection when the contract does. Truthiness and `bool("false")` cannot parse a boolean field. Python booleans also satisfy `isinstance(value, int)`. Exercise both directions of that boundary.
- For time or quantities, check units, timezone semantics, inclusive endpoints, finite values and round trips. For a versioned record, specify how extra keys and unknown versions are handled. Preserve extension fields when interoperability requires that.
- For a project already using Pydantic v2, test the actual decoder. [Strict validation](https://docs.pydantic.dev/latest/concepts/strict_mode/) can accept different representations from JSON and from Python objects. Use `model_validate_json` for raw JSON and `model_validate` for decoded objects. Keep model construction that bypasses validation away from external data.

For example, this contract requires an explicit boolean. Both outcomes are legitimate.

```python
from pydantic import BaseModel, ConfigDict, StrictBool


class Decision(BaseModel):
    model_config = ConfigDict(extra="forbid")
    accepted: StrictBool
```

Verify that `{"accepted": false}` round-trips and that `{}`, `{"accepted": 0}` and `{"accepted": "false"}` are rejected. Only close a schema to extra keys when the application owns that rule.

## Package and verify

- For a [uv-managed project](https://docs.astral.sh/uv/concepts/projects/sync/), use `uv lock --check` to verify the lock and `uv run --locked` for the repository’s normal commands. Review dependency and lockfile changes together. Preserve the chosen package manager in other projects.
- Start with a regression at the affected boundary. Exercise malformed input, the success path, an expected failure and cleanup. Use isolated temporary paths. Stub external services at their interfaces when the test concerns local logic.
- Select the configured formatter, linter, type checker and tests for the change. When editing distribution metadata, package data or entry points, build a wheel and exercise the installed artifact outside the checkout in a clean environment. Check imports, packaged resources and the CLI without relying on the source tree.
- Report which interpreter and commands ran and which compatibility checks remain outstanding. Keep expensive setup proportional to the change.
