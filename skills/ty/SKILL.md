---
name: ty
description: Use when checking Python types, configuring ty or its language server, or migrating an existing type-checking workflow to ty.
---

# ty

## When to use ty

Use ty when requested or configured. Check the repository’s CI and scripts first. Common signals include the following files and settings.

- `[tool.ty]` section in `pyproject.toml`
- A `ty.toml` configuration file

## How to invoke ty

Use the repository’s existing runner. In a locked uv project, prefer `uv run --locked ty` for a declared tool. A one-off `uvx` invocation may fetch a different release. Verify the source and version before using it.

- `uv run ty ...` uses the project environment and can update the lock.
- `uvx ty ...` - Use when ty is not a project dependency, or for quick one-off
  checks
- `ty ...` - Use if ty is installed globally

## Commands

### Type checking

```bash
ty check                      # Check all files in current directory
ty check path/to/file.py      # Check specific file
ty check src/                 # Check specific directory
```

For versions exposing `uv check`, consult `uv check --help` for support
including inline script dependencies. Older uv releases can use
`uv run --locked ty check` when the project already declares ty.

### Rule configuration

```bash
ty check --error possibly-unresolved-reference   # Treat as error
ty check --warn division-by-zero                 # Treat as warning
ty check --ignore import-not-found               # Disable rule
ty explain rule import-not-found                 # Explain the rule and its history
```

### Python version targeting

```bash
ty check --python-version 3.12     # Check against Python 3.12
ty check --python-platform linux   # Target Linux platform
```

## Configuration

ty is configured in `pyproject.toml` or `ty.toml`:

```toml
# pyproject.toml
[tool.ty.environment]
python-version = "3.12"

[tool.ty.rules]
possibly-unresolved-reference = "warn"
division-by-zero = "error"

[tool.ty.src]
include = ["src/**/*.py"]
exclude = ["**/migrations/**"]

[tool.ty.terminal]
output-format = "full"
```

### Per-file overrides

Use overrides to apply different rules to specific files, such as relaxing rules
for tests or scripts that have different typing requirements than production
code:

```toml
[[tool.ty.overrides]]
include = ["tests/**", "**/test_*.py"]

[tool.ty.overrides.rules]
possibly-unresolved-reference = "warn"
```

## Language server

This standalone skill leaves the editor and language server configuration
unchanged. Check the project's existing Python language server before
configuring `ty server` in a supported client.

## Migrating from other tools

### mypy → ty

```bash
mypy .                        → ty check
mypy path/to/file.py          → ty check path/to/file.py
```

### Pyright → ty

```bash
pyright .                     → ty check
pyright path/to/file.py       → ty check path/to/file.py
```

## Common patterns

### Don't add ignore comments

Fix the underlying type error where possible. If a suppression is warranted
by the project, document the reason and restrict it to the relevant rule.

```python
# Good: rule-specific ignore
x = undefined_var  # ty: ignore[unresolved-reference]

# Bad: blanket ty ignore
x = undefined_var  # ty: ignore

# Bad: tool agnostic blanket ignore
x = undefined_var  # type: ignore
```

## Documentation

For detailed information, read the official documentation:

- https://docs.astral.sh/ty/
