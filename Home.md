<html>
<body>
<!--StartFragment--><h1><span>Python Hello World</span></h1><h2><span>Overview</span></h2><p><span>This repository contains a simple Python console application developed using Visual Studio Code.</span></p><p><span>The purpose of this repository is to establish a reusable foundation for Python application development, including:</span></p><ul><li><p><span>Python application structure</span></p></li><li><p><span>Development environment configuration</span></p></li><li><p><span>Virtual environments</span></p></li><li><p><span>Dependency management</span></p></li><li><p><span>Application execution and debugging</span></p></li><li><p><span>Git source control</span></p></li><li><p><span>Feature branches and pull requests</span></p></li></ul><h2><span>Repository Information</span></h2>
| Property | Value |
|-- | --|
| Owner | sd-bauer |
| Repository | python-hello-world |
| Trunk branch | main |
| Source control | GitHub |
| Development environment | Visual Studio Code |
| Programming language | Python 3 |
| Operating system | Windows |

<h3><span>Verify the Active Python Interpreter</span></h3><pre><code><span>python -c "import sys; print(sys.executable)"</span></code></pre><p><span>The output should reference the repository's </span><code><span>.venv</span></code><span> directory.</span></p><h3><span>Verify the Active Pip Installation</span></h3><pre><code><span>python -m pip --version</span></code></pre><p><span>The output should reference the repository's virtual environment.</span></p><h2><span>Future Enhancements</span></h2><ul><li><p><span>Introduce unit testing using pytest.</span></p></li><li><p><span>Introduce type hints and static type checking.</span></p></li><li><p><span>Configure linting and formatting using Ruff.</span></p></li><li><p><span>Introduce structured Python packages and modules.</span></p></li><li><p><span>Introduce application configuration management.</span></p></li><li><p><span>Introduce exception handling and logging.</span></p></li><li><p><span>Introduce </span><code><span>pyproject.toml</span></code><span>.</span></p></li><li><p><span>Configure GitHub Actions for continuous integration.</span></p></li><li><p><span>Configure branch protection rules.</span></p></li><li><p><span>Explore Python application packaging and distribution.</span></p></li></ul><h2><span>Additional Resources</span></h2><ul><li><p><a href="https://docs.python.org/3/"><span>Python Documentation</span></a></p></li><li><p><a href="https://docs.python.org/3/library/"><span>Python Standard Library</span></a></p></li><li><p><a href="https://code.visualstudio.com/docs/languages/python"><span>Python in Visual Studio Code</span></a></p></li><li><p><a href="https://docs.python.org/3/library/venv.html"><span>Python Virtual Environments</span></a></p></li><li><p><a href="https://pypi.org/"><span>Python Package Index</span></a></p></li><li><p><a href="https://pip.pypa.io/en/stable/"><span>Pip Documentation</span></a></p></li><li><p><a href="https://peps.python.org/pep-0008/"><span>PEP 8 — Python Style Guide</span></a></p></li><li><p><a href="https://git-scm.com/doc"><span>Git Documentation</span></a></p></li><li><p><a href="https://docs.github.com/"><span>GitHub Documentation</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Python Hello World

## Overview

This repository contains a simple Python console application developed using Visual Studio Code.

The purpose of this repository is to establish a reusable foundation for Python application development, including:

- Python application structure
- Development environment configuration
- Virtual environments
- Dependency management
- Application execution and debugging
- Git source control
- Feature branches and pull requests

## Repository Information

| Property | Value |
|---|---|
| Owner | sd-bauer |
| Repository | python-hello-world |
| Trunk branch | main |
| Source control | GitHub |
| Development environment | Visual Studio Code |
| Programming language | Python 3 |
| Operating system | Windows |

[[GitHub Repository](https://github.com/sd-bauer/python-hello-world)](https://github.com/sd-bauer/python-hello-world)

## Prerequisites

Install the following software before beginning development:

| Software | Purpose |
|---|---|
| [[Python 3](https://www.python.org/downloads/)](https://www.python.org/downloads/) | Python interpreter and runtime |
| [[Visual Studio Code](https://code.visualstudio.com/)](https://code.visualstudio.com/) | Development environment |
| [[Git](https://git-scm.com/download/win)](https://git-scm.com/download/win) | Source control |

Verify the installations using PowerShell:

```powershell
python --version
git --version
code --version
```

### Visual Studio Code Extensions

Install the following Microsoft extensions:

- **Python** — Python language support.
- **Pylance** — IntelliSense, code completion, and type checking.
- **Python Debugger** — Application debugging.

## Local Development Setup

### Clone the Repository

```powershell
git clone https://github.com/sd-bauer/python-hello-world.git
cd python-hello-world
code .
```

### Create a Virtual Environment

From the Visual Studio Code integrated terminal, execute:

```powershell
python -m venv .venv
```

A virtual environment isolates the application's Python interpreter and installed packages from other Python environments on the same computer.

Each developer should create their own local virtual environment.

### Activate the Virtual Environment

```powershell
.\.venv\Scripts\Activate.ps1
```

The terminal prompt should now be prefixed with `(.venv)`.

If PowerShell prevents the activation script from executing, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

Retry the activation command. This execution policy change applies only to the current PowerShell session.

### Select the Python Interpreter

1. Open the Command Palette using `Ctrl + Shift + P`.
2. Select `Python: Select Interpreter`.
3. Select `.venv\Scripts\python.exe`.

### Install Dependencies

```powershell
python -m pip install -r requirements.txt
```

The Hello World application does not currently require any third-party dependencies.

## Project Structure

```text
python-hello-world/
├── .git/
├── .venv/
├── .gitignore
├── main.py
├── README.md
└── requirements.txt
```

| File or Directory | Description |
|---|---|
| `.git/` | Local Git repository metadata |
| `.venv/` | Local Python virtual environment |
| `.gitignore` | Files and directories excluded from source control |
| `main.py` | Application entry point |
| `README.md` | Repository documentation |
| `requirements.txt` | Python package dependencies |

The `.git` and `.venv` directories are not committed to GitHub.

## Application Entry Point

The application entry point is defined in `main.py`.

```python
def main():
    print("Hello, World!")


if __name__ == "__main__":
    main()
```

### Main Function

The `main()` function contains the primary application logic.

### Entry Point Condition

The `__name__ == "__main__"` condition ensures that the `main()` function executes when the file is run directly, but not when the file is imported as a module.

## Running the Application

### Integrated Terminal

```powershell
python main.py
```

### Visual Studio Code

1. Open `main.py`.
2. Click the **Run Python File** button in the upper-right corner of the editor.

### Expected Output

```text
Hello, World!
```

## Debugging

Visual Studio Code supports debugging Python applications using the Python Debugger extension.

### Start a Debugging Session

1. Open `main.py`.
2. Set a breakpoint by clicking to the left of a line number.
3. Press `F5`.
4. Select **Python Debugger** and **Python File**, if prompted.

### Debugging Shortcuts

| Keyboard Shortcut | Action |
|---|---|
| F5 | Start or continue debugging |
| Ctrl + F5 | Run without debugging |
| F9 | Toggle breakpoint |
| F10 | Step over |
| F11 | Step into |
| Shift + F11 | Step out |
| Shift + F5 | Stop debugging |

## Dependency Management

Python packages are managed using `pip`. Packages should be installed within the application's virtual environment.

### Install a Package

```powershell
python -m pip install package-name
```

### Upgrade a Package

```powershell
python -m pip install --upgrade package-name
```

### List Installed Packages

```powershell
python -m pip list
```

### Display Package Information

```powershell
python -m pip show package-name
```

### Update the Requirements File

```powershell
python -m pip freeze | Set-Content -Encoding utf8 requirements.txt
```

This command records the packages and versions installed in the active environment.

The updated `requirements.txt` file should be committed to source control when application dependencies change.

### Restore Dependencies

```powershell
python -m pip install -r requirements.txt
```

### Uninstall a Package

```powershell
python -m pip uninstall package-name
```

### Check Dependency Compatibility

```powershell
python -m pip check
```

### Deactivate the Virtual Environment

```powershell
deactivate
```

### Recreate the Virtual Environment

If the virtual environment becomes corrupted or needs to be recreated, close any running Python processes and execute the following commands from the repository root:

```powershell
deactivate
Remove-Item -Recurse -Force .venv
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Run `deactivate` only if the virtual environment is currently active.

## Source Control

### Branching Strategy

This repository follows a trunk-based development approach using short-lived feature branches.

The `main` branch represents the trunk and should remain in a functional state.

Changes should be developed on separate branches and merged into `main` through GitHub pull requests.

### Branch Naming Conventions

| Prefix | Purpose | Example |
|---|---|---|
| `feature/` | New functionality | `feature/hello-world` |
| `bugfix/` | Defect resolution | `bugfix/application-output` |
| `hotfix/` | Urgent corrections | `hotfix/runtime-error` |
| `refactor/` | Code restructuring | `refactor/entry-point` |
| `docs/` | Documentation changes | `docs/update-readme` |
| `chore/` | Maintenance | `chore/update-dependencies` |

### Create a Feature Branch

Synchronize the local trunk:

```powershell
git switch main
git pull origin main
```

Create and switch to a new branch:

```powershell
git switch -c feature/hello-world
```

Verify the current branch:

```powershell
git branch
```

### Commit Changes

Review pending changes:

```powershell
git status
git diff
```

Stage changes:

```powershell
git add .
```

Review staged changes:

```powershell
git diff --cached
```

Commit changes:

```powershell
git commit -m "Initial Python Hello World application"
```

### Push the Feature Branch

```powershell
git push -u origin feature/hello-world
```

Subsequent pushes can be performed using:

```powershell
git push
```

### Create a Pull Request

1. Navigate to the GitHub repository.
2. Select **Pull requests**.
3. Select **New pull request**.
4. Set the base branch to `main`.
5. Set the compare branch to the feature branch.
6. Review the proposed changes.
7. Enter a descriptive title and summary.
8. Create the pull request.

### Merge a Pull Request

The preferred merge strategy is **Squash and merge**.

Squash merging combines the feature branch's commits into a single commit on the trunk, maintaining a clean, linear commit history.

After merging, delete the remote feature branch.

### Synchronize the Local Trunk

```powershell
git switch main
git pull origin main
```

Delete the local feature branch:

```powershell
git branch -d feature/hello-world
```

If Git refuses to delete a squash-merged branch, verify that all intended changes are present in `main` before executing:

```powershell
git branch -D feature/hello-world
```

Remove stale remote branch references:

```powershell
git fetch --prune
```

## Source Control Exclusions

The `.gitignore` file should exclude local environments, generated files, and machine-specific configuration.

```gitignore
# Virtual environments
.venv/
venv/

# Python cache files
__pycache__/
*.py[cod]

# Local Visual Studio Code configuration
.vscode/

# Environment variables
.env

# Build artifacts
build/
dist/
*.egg-info/

# Testing and coverage artifacts
.pytest_cache/
.coverage
htmlcov/

# Linting cache
.ruff_cache/
```

Credentials, API keys, passwords, and other secrets must never be committed to source control.

## Python Coding Standards

Python code should generally follow the PEP 8 style guide.

### Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Variables | snake_case | `first_name` |
| Functions | snake_case | `get_message()` |
| Classes | PascalCase | `MessageService` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRIES` |
| Modules | snake_case | `message_service.py` |
| Packages | lowercase | `utilities` |

### General Guidelines

- Use four spaces for indentation.
- Use descriptive variable and function names.
- Keep functions focused on a single responsibility.
- Use type hints where appropriate.
- Document complex functions using docstrings.
- Avoid unnecessary global variables.
- Organize imports at the beginning of each file.
- Avoid committing unused imports or debugging code.
- Prefer Python's standard library when practical.

## Troubleshooting

| Issue | Resolution |
|---|---|
| Python command not recognized | Verify Python installation and PATH configuration |
| Virtual environment activation fails | Review the PowerShell execution policy |
| Incorrect Python interpreter | Use Python: Select Interpreter in VS Code |
| Module not found | Activate the virtual environment and restore dependencies |
| Package dependency conflicts | Execute `python -m pip check` |
| GitHub authentication fails | Authenticate through Git Credential Manager |
| Feature branch cannot be deleted | Verify the pull request was merged |
| Virtual environment appears in Git changes | Verify `.venv/` is included in `.gitignore` |

### Verify the Active Python Interpreter

```powershell
python -c "import sys; print(sys.executable)"
```

The output should reference the repository's `.venv` directory.

### Verify the Active Pip Installation

```powershell
python -m pip --version
```

The output should reference the repository's virtual environment.

## Future Enhancements

- Introduce unit testing using pytest.
- Introduce type hints and static type checking.
- Configure linting and formatting using Ruff.
- Introduce structured Python packages and modules.
- Introduce application configuration management.
- Introduce exception handling and logging.
- Introduce `pyproject.toml`.
- Configure GitHub Actions for continuous integration.
- Configure branch protection rules.
- Explore Python application packaging and distribution.

## Additional Resources

- [[Python Documentation](https://docs.python.org/3/)](https://docs.python.org/3/)
- [[Python Standard Library](https://docs.python.org/3/library/)](https://docs.python.org/3/library/)
- [[Python in Visual Studio Code](https://code.visualstudio.com/docs/languages/python)](https://code.visualstudio.com/docs/languages/python)
- [[Python Virtual Environments](https://docs.python.org/3/library/venv.html)](https://docs.python.org/3/library/venv.html)
- [[Python Package Index](https://pypi.org/)](https://pypi.org/)
- [[Pip Documentation](https://pip.pypa.io/en/stable/)](https://pip.pypa.io/en/stable/)
- [[PEP 8 — Python Style Guide](https://peps.python.org/pep-0008/)](https://peps.python.org/pep-0008/)
- [[Git Documentation](https://git-scm.com/doc)](https://git-scm.com/doc)
- [[GitHub Documentation](https://docs.github.com/)](https://docs.github.com/)