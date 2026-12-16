# Python Tooling Setup Reference

Full baseline snippets for bootstrapping or changing Python project tooling. Load this
only when creating or editing `pyproject.toml`, `.pre-commit-config.yaml`, or first-time
project setup commands.

Contents:
- uv environment setup
- uv configuration
- ruff configuration
- ty configuration
- pytest configuration
- pre-commit configuration

## uv Environment Setup

```bash
uv sync
```

`uv sync` creates `.venv` with the interpreter `requires-python` asks for and installs the locked
dependencies; `uv run` uses it without activation.

## uv Configuration

```toml
[tool.uv]
required-version = ">=0.13.5"
# Wheels only, so no package's build code runs at install time.
no-build = true
# Ignores releases younger than this, so a hijacked upload gets pulled before it reaches uv.lock.
exclude-newer = "5 days"
# Silences the experimental warnings of uv audit and the malware check.
preview-features = ["audit-command", "malware-check"]
```

## ruff Configuration

```toml
[tool.ruff]
line-length = 120
target-version = "py314"

[tool.ruff.format]
quote-style = "single"
indent-style = "space"
docstring-code-format = true

[tool.ruff.lint]
select = [
    "E",     # Errors
    "F",     # Pyflakes
    "I",     # isort
    "S",     # flake8-bandit (security)
    "T20",   # flake8-print
    "ASYNC", # flake8-async
    "A",     # flake8-builtins
    "B",     # flake8-bugbear
    "C4",    # flake8-comprehensions
    "C90",   # McCabe complexity
    "DTZ",   # flake8-datetimez
    "ARG",   # flake8-unused-arguments
    "BLE",   # flake8-blind-except
    "ERA",   # eradicate (commented code)
    "ANN",   # flake8-annotations
    "FAST",  # FastAPI
    "RET",   # flake8-return
    "SIM",   # flake8-simplify
    "PTH",   # flake8-use-pathlib
    "UP",    # pyupgrade
    "RUF",   # Ruff-specific
]

[tool.ruff.lint.mccabe]
max-complexity = 12

[tool.complexipy]
paths = ["app", "tests"]
max-complexity-allowed = 12

[tool.ruff.lint.flake8-unused-arguments]
ignore-variadic-names = true

[tool.ruff.lint.flake8-annotations]
allow-star-arg-any = true

[tool.ruff.lint.per-file-ignores]
"tests/**/*.py" = ["S101", "ARG", "ANN"]
"migrations/*" = ["ANN"]
"app/infrastructure/db/models/*" = ["UP037"]  # quoted relationship targets: TYPE_CHECKING-only imports

[tool.ruff.lint.isort]
known-local-folder = ["tests", "app", "scripts"]
split-on-trailing-comma = true
combine-as-imports = true
case-sensitive = false
detect-same-package = true
order-by-type = false
force-sort-within-sections = true
```

## ty Configuration

```toml
[tool.ty.rules]
unused-type-ignore-comment = "ignore"
```

## pytest Configuration

```toml
[tool.pytest]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
addopts = ["-ra"]
filterwarnings = ["error"]
```

The native `[tool.pytest]` table needs pytest 9+; pytest 8 ignores it without a warning and runs with
defaults.

Switch `asyncio_default_fixture_loop_scope` and `asyncio_default_test_loop_scope` to `"session"`
only when the project actually uses session-scoped async fixtures; the fixture setting alone
leaves function-scoped tests on a different event loop than the fixtures.

## pre-commit Configuration

The runner is `prek` (`uv run prek install`), which reads this file. Ruff and ty must run from
the project's uv environment, so keep them as local hooks.

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-added-large-files
      - id: check-json
      - id: check-toml
      - id: check-yaml
      - id: check-merge-conflict

  - repo: local
    hooks:
      - id: ruff-check
        name: ruff check
        entry: uv run ruff check --fix
        language: system
        types: [python]
      - id: ruff-format
        name: ruff format
        entry: uv run ruff format
        language: system
        types: [python]
      - id: ty
        name: ty check
        entry: uv run ty check
        language: system
        types: [python]
        pass_filenames: false
      - id: uv-audit
        name: uv audit
        # --locked: report only, never rewrite uv.lock.
        entry: uv audit --locked
        language: system
        files: ^(uv\.lock|pyproject\.toml|uv\.toml)$
        pass_filenames: false
```
