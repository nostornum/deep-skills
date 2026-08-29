---
name: lefthook
description: Configure and manage git hooks with lefthook. Use when setting up pre-commit, pre-push, or other git hooks, adding linting/formatting/type-checking to a commit workflow, writing or editing lefthook.yml, or troubleshooting hook execution. Covers jobs, parallel execution, staged file filtering, stage_fixed, skip/only conditions, and lefthook-local overrides.
license: MIT
metadata:
  version: "1.1"
---

# lefthook

Lefthook is a fast, language-agnostic git hooks manager. It replaces pre-commit, husky, and similar tools.

For the full property reference see [references/configuration.md](references/configuration.md).

## When to use lefthook

Use lefthook when:
- A `lefthook.yml` (or `.lefthook.yml`, `lefthook.toml`, etc.) is present in the project
- The user wants to add git hooks for linting, formatting, or type-checking
- The user asks about `lefthook install`, hook execution, or `lefthook-local.yml`

## Installation

### In a uv Python project (preferred for Python repos)

```bash
uv add --dev lefthook
uv run lefthook install   # writes hooks into .git/hooks/
```

### Other package managers

```bash
# npm / pnpm / yarn
npm install --save-dev lefthook && npx lefthook install

# Homebrew
brew install lefthook && lefthook install
```

## Config file

Lefthook reads the first config file it finds (use only one format per project):

| Format | File names |
|--------|-----------|
| YAML   | `lefthook.yml` / `lefthook.yaml`, with optional leading dot or `.config/` location |
| TOML   | `lefthook.toml`, with optional leading dot or `.config/` location |
| JSON   | `lefthook.json` or `lefthook.jsonc`, with optional leading dot or `.config/` location |

Keep exactly one main config in a project: if several are present, Lefthook picks one without reporting which. A corresponding `lefthook-local` file may use any supported format, and can be used by itself for local-only hooks.

## Config structure

```
root
└── <git-hook-name>           # e.g. pre-commit, pre-push, commit-msg
    ├── parallel: true/false
    ├── piped: true/false
    └── jobs:
        - name: <label>
          run: <shell command>
          glob: "*.py"
          stage_fixed: true
```

### Minimal example

```yaml
# lefthook.yml

pre-commit:
  jobs:
    - run: echo "hello from pre-commit"
```

### Parallel jobs with staged file filtering

```yaml
pre-commit:
  parallel: true
  jobs:
    - name: format
      glob: "*.py"
      run: uv run ruff format {staged_files}
      stage_fixed: true
    - name: lint
      glob: "*.py"
      run: uv run ruff check --fix {staged_files}
      stage_fixed: true
    - name: typecheck
      glob: "*.py"
      run: uv run ty check {staged_files}
```

## File templates in `run`

| Template | Expands to |
|----------|-----------|
| `{staged_files}` | Files staged for commit (filtered by `glob`) |
| `{push_files}` | Committed but not yet pushed files |
| `{all_files}` | All git-tracked files |
| `{files}` | Output of a custom `files:` command |
| `{cmd}` | The shared command/script value; useful for local wrappers |
| `{0}` | All git hook arguments as a single string |
| `{1}`, `{2}` … | Individual git hook arguments |
| `{lefthook_job_name}` | Current job name |

## Key job properties

| Property | Description |
|----------|-------------|
| `name` | Label shown in output; enables merging with `lefthook-local.yml` |
| `run` | Shell command to execute |
| `glob` | File pattern(s) to filter the files template |
| `root` | Working directory; also filters file paths |
| `stage_fixed` | Auto `git add` modified files after run (`pre-commit` only) |
| `skip` | Skip conditions: `merge`, `rebase`, `ref: main`, `run: <cmd>` |
| `only` | Inverse of `skip` — run only when condition is met |
| `env` | Environment variables for the job |
| `tags` | Tags for selective exclusion via `exclude_tags` |
| `fail_text` | Custom failure message |
| `priority` | Execution order when sequential (0 = last) |
| `group` | Nested sub-jobs with their own `parallel`/`piped` flow |

`glob` is evaluated from the Git repository root even when `root` changes the working directory. With Lefthook's default glob matcher, `src/**/*.py` does not match `src/file.py`; add a separate `src/*.py` pattern or configure `glob_matcher: doublestar` when that behavior is needed.

## Common patterns

### Skip on merge/rebase

```yaml
pre-commit:
  jobs:
    - name: lint
      run: yarn lint {staged_files}
      skip:
        - merge
        - rebase
```

### Run only on specific branches

```yaml
pre-push:
  jobs:
    - name: full-test-suite
      run: pytest
      only:
        - ref: main
```

### Piped sequential jobs (stop on failure)

```yaml
pre-commit:
  piped: true
  jobs:
    - run: uv run ruff format {staged_files}
      stage_fixed: true
    - run: uv run ruff check --fix {staged_files}
      stage_fixed: true
    - run: uv run ty check {staged_files}
```

### Grouped sub-jobs

```yaml
pre-commit:
  parallel: true
  jobs:
    - name: db-migrate
      root: backend/
      group:
        piped: true
        jobs:
          - run: uv run alembic upgrade head
          - run: uv run pytest tests/db/
    - name: lint
      run: uv run ruff check {staged_files}
```

## lefthook-local.yml

Personal overrides that should not be committed. Add to global `~/.gitignore`.

```yaml
# lefthook-local.yml — personal overrides, not committed

pre-commit:
  parallel: true          # run everything in parallel locally
  jobs:
    - name: typecheck
      skip: true          # skip ty locally for speed
```

Named jobs (those with `name:`) are merged by name; unnamed jobs are appended.

## CLI commands

```bash
lefthook install          # install hooks into .git/hooks/
lefthook uninstall        # remove hooks
lefthook run pre-commit   # run a hook manually
lefthook run pre-commit --job lint        # run a named job
lefthook run pre-commit --command lint    # run a legacy commands: entry
lefthook validate         # validate lefthook.yml
lefthook dump             # print the merged effective config
```

## Tips

- Run `lefthook install` after cloning a non-NPM project. Changing the config does not require reinstallation: Lefthook reads it each time a hook runs. The NPM package installs hooks through its postinstall script.
- Use `parallel: true` at the hook level to speed up independent jobs
- Use `piped: true` when jobs must run in order and depend on each other
- `stage_fixed: true` is only meaningful on the `pre-commit` hook
- Use `lefthook dump` to debug the merged config when using `extends` or `lefthook-local.yml`
