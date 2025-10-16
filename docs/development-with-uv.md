# Development workflow with uv

This project now recommends [uv](https://github.com/astral-sh/uv) for managing
Python versions and dependencies. The configuration keeps the packaging setup in
`pyproject.toml` and adds a pinned interpreter via `.python-version` so the
commands below use Python 3.11 by default.

## Prerequisites

1. Install uv following the upstream instructions: <https://docs.astral.sh/uv/getting-started/>
2. Ensure the Python version specified in `.python-version` is available. uv can
   download it automatically when `UV_PYTHON_DOWNLOADS=prompt` (default).

## Create an isolated environment

```bash
uv sync
```

`uv sync` reads the dependencies declared in `pyproject.toml` and installs them
into a `.venv/` directory that is automatically ignored by Git. You can refresh
or upgrade dependencies at any time by re-running the same command.

## Running commands

Use `uv run` to execute project commands inside the managed environment:

```bash
uv run python -m pip list
uv run python -m build
```

Notebook users can start Jupyter with:

```bash
uv run jupyter notebook notebook/1_data_loading.ipynb
```

## Keeping dependencies reproducible

To capture the fully resolved dependency graph, generate `uv.lock`:

```bash
uv pip compile pyproject.toml -o uv.lock
```

Committing `uv.lock` ensures everyone receives identical versions. The command
requires network access; regenerate the file whenever dependencies change.

## Updating or adding dependencies

Add a new runtime dependency with:

```bash
uv add <package>
```

Development-only tools can be installed with the `--dev` flag. uv will update
`pyproject.toml` for you and prompt to refresh the lock file if present.

## Publishing the package

Run builds and upload artifacts using uv:

```bash
uv build          # Builds wheel and sdist into the dist/ directory
uv publish        # Uploads the distributions to PyPI (configure credentials first)
```

Refer to the uv documentation for more commands and detailed behaviour.
