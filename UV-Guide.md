# UV: The Fast Python Package Manager

UV is an extremely fast Python package installer and resolver written in Rust, created by Astral (the team behind Ruff). It's designed to replace pip, pip-tools, pipx, poetry, pyenv, and virtualenv with a single, blazingly fast tool.

## Why UV?

- **Speed**: 10-100x faster than pip for most operations
- **Drop-in replacement**: Works with existing `requirements.txt` files
- **All-in-one**: Handles packages, virtual environments, Python versions, and project management
- **Cross-platform**: Works on macOS, Linux, and Windows
- **No dependencies**: Ships as a single static binary

---

## Installation

### macOS and Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Windows (PowerShell)

```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Using pip (any platform)

```bash
pip install uv
```

### Using Homebrew (macOS)

```bash
brew install uv
```

Verify the installation:

```bash
uv --version
```

---

## Quick Start

### Creating a New Project

UV can scaffold a new Python project with proper structure:

```bash
uv init my_project
cd my_project
```

This creates:
```
my_project/
├── .python-version
├── README.md
├── hello.py
└── pyproject.toml
```

### Running Python Scripts

Run a script directly without manual environment setup:

```bash
uv run hello.py
```

UV automatically creates a virtual environment and installs dependencies.

---

## Managing Virtual Environments

### Creating a Virtual Environment

```bash
# Create a venv in the current directory
uv venv

# Create with a specific name
uv venv .venv

# Create with a specific Python version
uv venv --python 3.12
```

### Activating the Environment

UV creates standard virtual environments, so activation works the normal way:

```bash
# macOS/Linux
source .venv/bin/activate

# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# Windows (cmd)
.venv\Scripts\activate.bat
```

### Using UV Without Activation

You can skip activation entirely using `uv run`:

```bash
uv run python my_script.py
uv run pytest
uv run flask run
```

---

## Installing Packages

### Basic Installation

```bash
# Install a single package
uv pip install requests

# Install multiple packages
uv pip install requests flask sqlalchemy

# Install with version constraint
uv pip install "requests>=2.28.0"
uv pip install "django>=4.0,<5.0"
```

### Installing from Requirements Files

```bash
# Install from requirements.txt
uv pip install -r requirements.txt

# Install from multiple files
uv pip install -r requirements.txt -r requirements-dev.txt
```

### Installing in Editable Mode

```bash
# Install current project in editable mode
uv pip install -e .

# Install another local package
uv pip install -e ../my-other-package
```

### Installing from Git

```bash
uv pip install git+https://github.com/user/repo.git
uv pip install git+https://github.com/user/repo.git@v1.0.0
uv pip install git+https://github.com/user/repo.git@main
```

---

## Project Dependency Management

UV uses `pyproject.toml` for project configuration. This is the modern, standard approach.

### Adding Dependencies

```bash
# Add a runtime dependency
uv add requests

# Add multiple dependencies
uv add requests flask sqlalchemy

# Add with version constraint
uv add "requests>=2.28"

# Add a development dependency
uv add --dev pytest black ruff

# Add an optional dependency group
uv add --optional docs sphinx
```

### Removing Dependencies

```bash
uv remove requests
uv remove --dev pytest
```

### The Lock File

UV creates a `uv.lock` file that locks all dependencies to exact versions:

```bash
# Sync environment with lock file
uv sync

# Update lock file without syncing
uv lock

# Upgrade all packages to latest compatible versions
uv lock --upgrade

# Upgrade a specific package
uv lock --upgrade-package requests
```

### Example pyproject.toml

```toml
[project]
name = "my_project"
version = "0.1.0"
description = "My awesome project"
readme = "README.md"
requires-python = ">=3.10"
dependencies = [
    "requests>=2.28.0",
    "flask>=3.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0.0",
    "black>=23.0.0",
    "ruff>=0.1.0",
]
docs = [
    "sphinx>=7.0.0",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.uv]
dev-dependencies = [
    "pytest>=7.0.0",
    "mypy>=1.0.0",
]
```

---

## Managing Python Versions

UV can install and manage Python interpreters directly.

### Installing Python

```bash
# Install a specific version
uv python install 3.12

# Install multiple versions
uv python install 3.10 3.11 3.12

# Install the latest version
uv python install
```

### Listing Available Versions

```bash
# List installed versions
uv python list

# List all available versions
uv python list --all-versions
```

### Pinning a Project's Python Version

```bash
# Pin to a specific version (creates .python-version)
uv python pin 3.12
```

### Using a Specific Python Version

```bash
# Create venv with specific version
uv venv --python 3.11

# Run with specific version
uv run --python 3.12 python script.py
```

---

## Compiling Requirements

UV can compile abstract dependencies into locked requirements files, similar to pip-tools.

### Creating requirements.txt from pyproject.toml

```bash
# Compile dependencies to requirements.txt
uv pip compile pyproject.toml -o requirements.txt

# Include dev dependencies
uv pip compile pyproject.toml --extra dev -o requirements-dev.txt

# Upgrade all packages during compile
uv pip compile pyproject.toml --upgrade -o requirements.txt
```

### Creating from requirements.in

```bash
# requirements.in
# requests
# flask>=3.0

uv pip compile requirements.in -o requirements.txt
```

---

## Running Tools (Replacing pipx)

UV can run Python CLI tools without permanent installation:

```bash
# Run a tool directly (downloads if needed)
uv tool run black my_file.py
uv tool run ruff check .

# Shorthand using uvx
uvx black my_file.py
uvx ruff check .

# Run specific version
uvx black@23.12.0 my_file.py

# Run with extra dependencies
uvx --with rich httpie https://example.com
```

### Installing Tools Globally

```bash
# Install a tool globally
uv tool install black
uv tool install ruff

# List installed tools
uv tool list

# Upgrade a tool
uv tool upgrade black

# Uninstall
uv tool uninstall black
```

---

## Common Workflows

### Starting a New Project

```bash
# Create project
uv init my_api
cd my_api

# Add dependencies
uv add fastapi uvicorn sqlalchemy
uv add --dev pytest httpx

# Run the app
uv run uvicorn main:app --reload
```

### Working with an Existing Project

```bash
# Clone and enter project
git clone https://github.com/user/project.git
cd project

# Sync dependencies (creates venv if needed)
uv sync

# Run tests
uv run pytest

# Run the application
uv run python main.py
```

### Migrating from pip

```bash
# If you have requirements.txt
uv venv
uv pip install -r requirements.txt

# Or convert to pyproject.toml approach
uv init
# Then add dependencies from requirements.txt
```

### CI/CD Example (GitHub Actions)

```yaml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Install uv
        uses: astral-sh/setup-uv@v4
        
      - name: Set up Python
        run: uv python install 3.12
        
      - name: Install dependencies
        run: uv sync
        
      - name: Run tests
        run: uv run pytest
```

---

## Useful Commands Reference

| Command | Description |
|---------|-------------|
| `uv init` | Create a new project |
| `uv add <pkg>` | Add a dependency |
| `uv remove <pkg>` | Remove a dependency |
| `uv sync` | Sync environment with lock file |
| `uv lock` | Update the lock file |
| `uv run <cmd>` | Run a command in the environment |
| `uv venv` | Create a virtual environment |
| `uv pip install` | Install packages (pip-compatible) |
| `uv pip compile` | Compile requirements |
| `uv python install` | Install a Python version |
| `uv tool run` / `uvx` | Run a tool without installing |
| `uv tool install` | Install a CLI tool globally |
| `uv cache clean` | Clear the cache |
| `uv self update` | Update uv itself |

---

## Tips and Best Practices

1. **Use `uv run` instead of activating**: Skip the activation step and just prefix commands with `uv run`.

2. **Let UV manage Python**: Use `uv python install` instead of pyenv or system Python for consistent environments.

3. **Commit your lock file**: Always commit `uv.lock` to version control for reproducible builds.

4. **Use `uv sync` in CI**: It's faster than `uv pip install` and ensures exact versions.

5. **Leverage caching**: UV has aggressive caching. Use `uv cache clean` only when necessary.

6. **Use `uvx` for one-off tools**: Run formatters or linters without polluting your project dependencies.

---

## Troubleshooting

### Clear Cache

```bash
uv cache clean
```

### Verbose Output

```bash
uv sync -v
uv pip install requests -v
```

### Force Reinstall

```bash
uv pip install --reinstall requests
uv sync --reinstall
```

### Check for Conflicts

```bash
uv pip check
```

---

## Resources

- [Official Documentation](https://docs.astral.sh/uv/)
- [GitHub Repository](https://github.com/astral-sh/uv)
- [Astral Blog](https://astral.sh/blog)
