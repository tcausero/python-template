# python-template

A personal Python project template with Poetry, Ruff, Mypy, Pytest, and Pre-commit.

## Starting a new project

### 1. Copy the template

Clone or copy this repository, then rename the folder to your project name.

### 2. Create a conda environment

```bash
conda create -n <project-name> python=3.12
conda activate <project-name>
```

### 3. Install Poetry

If Poetry is not already installed in the environment:

```bash
pip install poetry
```

### 4. Update project metadata

Edit `pyproject.toml` and replace the placeholder values:

```toml
[tool.poetry]
name = "your-project-name"
description = "Your project description"
```

### 5. Install dependencies

```bash
poetry install
```

This creates a virtual environment and installs all dev dependencies (pytest, ruff, mypy, pre-commit).

### 6. Set up pre-commit hooks

```bash
poetry run pre-commit install
```

This installs the git hooks so Ruff and Mypy run automatically before each commit.

### 7. Register the Jupyter kernel

Jupyter should be installed in your conda base environment. This repo only adds `ipykernel` to expose the project's virtual environment as a kernel.

To install Jupyter in the base env if needed:
```bash
conda activate base
conda install jupyter
```

Then register the project kernel:
```bash
conda activate <project-name>
poetry run python -m ipykernel install --user --name <project-name> --display-name "Python (<project-name>)"
```

The kernel will then appear in Jupyter's kernel selector when launching notebooks from the base env.

### 8. Start coding

Add your source files under `src/` and your tests under `tests/`.

## VS Code / Cursor setup

Install the [Ruff extension](https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff), then add this to your `.vscode/settings.json`:

```json
{
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll.ruff": "explicit",
      "source.organizeImports.ruff": "explicit"
    }
  }
}
```

This formats and auto-fixes lint issues (including import sorting) every time you save a Python file.
