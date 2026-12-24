---
name: python-tooling
description: Use when adding, removing, or upgrading a dependency, bootstrapping or changing Python tooling in `pyproject.toml` or `.pre-commit-config.yaml`, or deciding what to run after a code change — `uv audit` vulnerability checks, ruff formatting/linting, ty type checking, complexipy, pytest and pytest-asyncio settings, coverage gate, prek hooks, Makefile wrappers, CI quality jobs, and `DeprecationWarning` / `filterwarnings` policy.
---

# Python Tooling

Recommended baseline for modern Python projects. Prefer `pyproject.toml` for tool configuration when the tool supports it, keep tool-specific files when it does not (for example `.pre-commit-config.yaml`), and expose common workflows either through direct `uv run ...` commands or optional `make` wrappers. Adapt command names to the repo instead of assuming one fixed Makefile surface.

> Requires Python 3.14+, uv 0.13.5+, ruff, ty.

**Related**: `python-code-style`, `python-testing`, `project-scaffolding`.

For code style rules use `python-code-style`. For test layout and helpers use `python-testing`.

For first-time project setup, full `pyproject.toml` tool snippets, and the baseline
`.pre-commit-config.yaml`, load `references/setup.md`.

## uv — Dependency Management

### Adding Dependencies

```bash
uv add <package>           # production dependency
uv add --group dev <package>  # dev dependency
uv remove <package>        # also drops it from uv.lock and the environment
```

For new dependencies, let uv resolve the latest compatible version; never guess version numbers. Existing locked versions are preferred while compatible. Use `uv lock --upgrade-package <package>` when intentionally upgrading a dependency within the project's version constraints.

### Running Commands

When you invoke tools directly, run them through `uv run`:

```bash
uv run pytest
uv run ruff check
uv run alembic upgrade head
```

This ensures the correct virtualenv and dependencies are used regardless of shell activation state.

### Auditing Dependencies

```bash
uv audit --locked --preview-features audit-command
```

Run it after adding or upgrading a dependency; the pre-commit hook and CI run it too. It checks every locked package, dev group included, against OSV advisories and exits non-zero on a finding; `--locked` fails instead of rewriting `uv.lock`. Fix a finding by moving the package to its "Fixed in" version: raise its pin in `pyproject.toml`, or run `uv lock --upgrade-package <package>` when the constraint already allows the fix; when a parent caps a transitive package below the fix, upgrade the parent. A fix younger than the `exclude-newer` cooldown stays filtered until you set `<package> = false` under `[tool.uv.exclude-newer-package]` for it and any package released in lockstep; remove the entry once the release ages past the cooldown. For an advisory with no fix yet, list its ID under `[tool.uv.audit] ignore-until-fixed` in `pyproject.toml`, which the hook and CI both read, so it resurfaces once a fix ships; never skip the hook. Load `references/setup.md` for the matching `[tool.uv]` settings.

## ruff — Formatting and Linting

Ruff owns formatting, linting, and import sorting. Do not add black, isort, or flake8
separately unless the repo has a specific migration constraint.

Baseline choices:
- **120-character lines** — wide enough for modern screens, narrow enough for side-by-side diffs
- **Single quotes** — less visual noise than double quotes
- **Tests ignore S101** (assert), **ARG** (unused arguments), and **ANN** (annotations) — these are normal in test code
- **isort integrated** — import sorting handled by ruff, no separate isort config needed

Load `references/setup.md` when creating or changing the full ruff configuration.

### Usage

```bash
# After an edit: only the files you changed
uv run ruff check --fix <paths>
uv run ruff format <paths>

# Whole project: `make lint` if the project exposes Make targets, otherwise
uv run ruff check --fix .
uv run ruff format .
```

**Always run the formatter+linter after changing any Python file**, on the files you changed. Fix before formatting: an autofix can leave code that `ruff format --check` rejects. `make lint` reformats the whole project, so use it only when the repository is already clean or the task is the cleanup.

## ty — Type Checking

```bash
# If the project exposes a Make target
make typecheck

# Otherwise run ty directly
uv run ty check
```

Load `references/setup.md` when creating or changing the full ty configuration.

## pytest — Test Configuration

Use pytest through the repo's wrapper or `uv run pytest`. Keep output compact enough to
spot failures quickly.

- Use `asyncio_mode = "auto"` so async tests run without `@pytest.mark.asyncio`
- Use `addopts = ["-ra"]` for compact extra summaries of skipped, xfailed, and failed tests
- Always set `asyncio_default_fixture_loop_scope`: unset, its deprecation warning aborts pytest 9.2+ under `filterwarnings = ["error"]`. Set it and `asyncio_default_test_loop_scope` to `"session"` when async fixtures are session-scoped, as `app` and `client` in `python-testing` are; the fixture setting alone leaves tests on a different event loop. With only function-scoped async fixtures use `"function"`
- Use `filterwarnings = ["error"]` to fail on warnings. Put targeted exceptions for intentionally suppressed third-party warnings after `"error"`; the last matching filter wins
- Load `references/setup.md` when creating or changing the baseline pytest configuration

## Zero Warnings Policy

The app, tests, migrations, and any scripts must run cleanly — no deprecation notices, `RuntimeWarning`s, or stray tracebacks. A noisy run hides real problems.

When a warning or non-fatal error appears:

1. **Surface it to the user immediately.** State what the warning is, where it came from, and whether it looks actionable.
2. **Propose a concrete next step**, one of:
   - **Fix it** — upgrade the dependency, change the API call, or adjust the code. Preferred when the warning points at your code.
   - **Suppress it** — add a targeted `filterwarnings` entry (pytest) or `warnings.filterwarnings(...)` (app) scoped to the exact message, module, and category. Never silence broad categories.
   - **Track it** — if it is a third-party issue that cannot be fixed now, link the upstream issue in a comment next to the suppression so it can be removed later.
3. **Never swallow errors silently.** A bare `except Exception: pass` or unchecked warning is a bug hiding in plain sight.

Example of a narrow suppression:

```toml
[tool.pytest]
filterwarnings = [
    "error",
    # upstream issue: github.com/org/lib/issues/123 — remove when fixed
    "ignore:The @wait_container_is_ready decorator is deprecated:DeprecationWarning:testcontainers.community.memcached",
]
```

The rule: a clean output is a feature. If you cannot make it clean, explain why, show the suppression, and link the follow-up.

## pre-commit

The hook runner is `prek` (`uv run prek install`, `uv run prek run --all-files`), not the
`pre-commit` package; it reads the same `.pre-commit-config.yaml`. Hooks should run project
tools from the project's uv environment. Keep ruff and ty as `repo: local` hooks using
`uv run`; do not use `astral-sh/ruff-pre-commit` for the baseline. A local `uv audit`
hook runs only when `uv.lock`, `pyproject.toml`, or `uv.toml` changes. Load `references/setup.md`
for the full `.pre-commit-config.yaml` snippet.

## Optional Makefile Workflow

If the project uses `make`, use its targets for whole-project workflows. If it does not, run the equivalent `uv run ...` commands directly.

| Command | What it does |
|---------|-------------|
| `make lint` | Format + lint with auto-fix |
| `make lint-no-format` | Lint only, no format check (`ruff check`) |
| `make typecheck` | Type check with ty |
| `make complexitycheck` | Cognitive complexity check with complexipy |
| `make test` | Run pytest |
| `make test-coverage` | Tests with 90% coverage gate (`--cov-fail-under=90 --cov-precision=2`; without the precision, 89.5% passes) |
| `make check` | lint + typecheck + complexitycheck + test-coverage (full quality gate) |

### Workflow Rules

1. **After every Python code change**: run the formatter+linter pair on the changed files (`uv run ruff check --fix <paths>`, then `uv run ruff format <paths>`; `make lint` only when the repository is already clean)
2. **Before opening a PR**: run the full local quality gate (`make check` or the equivalent direct command sequence); `make check` starts with `make lint`, so on a repository that is not formatter-clean run `make lint-no-format typecheck complexitycheck test-coverage` instead
3. **If the repo defines wrappers**: keep wrapper names boring and obvious (`lint`, `typecheck`, `test`, `check`)
4. **If the repo does not define wrappers**: document the direct `uv run ...` commands instead of adding `make` just for habit

## CI Pipeline

For uv-managed services, commit `uv.lock` alongside `pyproject.toml`. Start each CI job with `uv sync --locked`, including the dependency groups and extras that job needs, so missing or outdated lockfiles fail before checks run.

A minimal CI pipeline usually runs:

1. **Lint job**: `ruff format --check` + `ruff check` (CI checks, doesn't fix) + `ty check` + `complexipy`
2. **Test job**: `pytest` (after lint passes)
3. **Audit job** with `UV_MALWARE_CHECK=1` and `UV_PREVIEW_FEATURES=audit-command,malware-check`: `uv sync --locked`, then `uv audit --locked`

CI checks formatting even though hooks format locally: a hook can be skipped with `--no-verify` or never installed in a clone. The CI lint job should use the direct commands; `make lint-no-format` runs only `ruff check`.

The malware check compares locked packages against OSV malware advisories and fails closed when OSV is unreachable, so set `UV_MALWARE_CHECK` only in the CI audit job, not in local runs or Docker builds.

## Gotchas

- `uv add` respects compatibility constraints and existing locked versions; it does not automatically upgrade every package to its latest release
- `uv run` is required even with an activated venv if you want consistent behavior in CI
- ruff replaces black, isort, and most flake8 plugins — don't add those separately
- ty does not read mypy error codes: `# type: ignore[assignment]` suppresses nothing. Use `# ty: ignore[<rule>]` (or `# type: ignore[ty:<rule>]`); a bare `# type: ignore` silences every diagnostic on the line
- Treat `make` targets as optional convenience wrappers, not as part of Python itself — some projects expose only direct `uv run ...` commands
- If a tool requires its own config file, keep it there instead of forcing everything into `pyproject.toml`
- `uv audit` queries OSV over the network; offline it errors instead of passing
- `no-build = true` blocks a dependency that ships only a source distribution. `no-binary-package = ["<package>"]` exempts it; `no-build-package` only adds to the block list
- Adding `exclude-newer` to an existing project makes `--locked` fail until `uv lock` runs, and that run downgrades anything younger than the cooldown, or fails if the constraint allows nothing older. Afterwards `uv.lock` stores the span, so only a new resolution moves the cutoff
- `exclude-newer` treats a file without PEP 700 `upload-time` as unavailable, which hits private indexes; exempt those packages with `<package> = false` under `[tool.uv.exclude-newer-package]`
- A uv older than 0.11.7 that meets an unknown key in `[tool.uv]` warns `unknown field` and ignores the whole table, `required-version` included, so it rewrites `uv.lock` without the cooldown. Upgrade uv; an older copy may come first on `PATH` (`which -a uv`)
