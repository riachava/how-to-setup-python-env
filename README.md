# How to Setup Python Environment

This guide provides detailed instructions for setting up a Python development environment on macOS using Homebrew, virtualenv, and uv.

## Prerequisites

- macOS (this guide assumes you're on macOS)
- Homebrew already installed (if not, install from [brew.sh](https://brew.sh))

## Step 1: Install/Update Python via Homebrew

First, ensure you have the latest version of Python installed:

```bash
# Update Homebrew to get the latest package information
brew update

# Install the latest Python version
brew install python

# Verify the installation
python3 --version
```

**Note:** Homebrew installs Python 3 as `python3`. The `python` command may still point to the system Python (which is Python 2.7 on older macOS versions). Always use `python3` when working with Python 3.

### Updating Python

If Python is already installed via Homebrew and you want to update to the latest version:

```bash
# Update Homebrew
brew update

# Upgrade Python to the latest version
brew upgrade python
```

## Step 2: Install virtualenv

virtualenv is a tool to create isolated Python environments. Install it using pip:

```bash
# Install virtualenv globally
pip3 install virtualenv

# Verify the installation
virtualenv --version
```

**Alternative:** You can also use `python3 -m venv` (which is built into Python 3.3+), but this guide focuses on using the `virtualenv` package.

## Step 3: Install uv

[uv](https://github.com/astral-sh/uv) is an extremely fast Python package installer and resolver written in Rust. Install it using Homebrew:

```bash
# Install uv via Homebrew
brew install uv

# Verify the installation
uv --version
```

**Alternative installation methods:**

If you prefer not to use Homebrew, you can install uv using the official installer:

```bash
# Install uv using the official installer
curl -LsSf https://astral.sh/uv/install.sh | sh
```

After installation, you may need to restart your terminal or run:
```bash
source $HOME/.cargo/env
```

## Step 4: Create a Virtual Environment

Navigate to your project directory and create a virtual environment:

```bash
# Navigate to your project directory
cd /path/to/your/project

# Create a virtual environment
virtualenv venv

# Or specify the Python version explicitly
virtualenv -p python3 venv
```

**Note:** The `venv` directory name is a convention, but you can name it anything you like (e.g., `env`, `.venv`, `myenv`).

## Step 5: Activate the Virtual Environment

Activate the virtual environment to start using it:

```bash
# Activate the virtual environment
source venv/bin/activate
```

Once activated, you'll see `(venv)` at the beginning of your terminal prompt, indicating that the virtual environment is active.

**To deactivate** the virtual environment later:
```bash
deactivate
```

## Step 6: Using uv for Dependency Management

With your virtual environment activated, you can use uv to manage dependencies:

### Installing Packages

```bash
# Install a single package
uv pip install package-name

# Install multiple packages
uv pip install package1 package2 package3

# Install from a requirements.txt file
uv pip install -r requirements.txt

# Install a package in development mode (editable)
uv pip install -e .
```

### Creating a requirements.txt

```bash
# Generate requirements.txt from installed packages
uv pip freeze > requirements.txt

# Or use uv's built-in requirements management
uv pip compile requirements.in -o requirements.txt
```

### Installing from requirements.txt

```bash
# Install all dependencies from requirements.txt
uv pip install -r requirements.txt
```

### Upgrading Packages

```bash
# Upgrade a specific package
uv pip install --upgrade package-name

# Upgrade all packages
uv pip install --upgrade -r requirements.txt
```

### Uninstalling Packages

```bash
# Uninstall a package
uv pip uninstall package-name
```

## Complete Workflow Example

Here's a complete example workflow for setting up a new Python project:

```bash
# 1. Navigate to your project directory
cd ~/my-python-project

# 2. Create a virtual environment
virtualenv venv

# 3. Activate the virtual environment
source venv/bin/activate

# 4. Install packages using uv
uv pip install requests pandas numpy

# 5. Generate requirements.txt
uv pip freeze > requirements.txt

# 6. When you're done, deactivate
deactivate
```

## Best Practices

1. **Always use a virtual environment**: Never install packages globally. Always create and use a virtual environment for each project.

2. **Activate before working**: Always activate your virtual environment before installing packages or running Python scripts.

3. **Version control**: Add `venv/` (or your virtual environment directory name) to your `.gitignore` file to avoid committing the virtual environment to version control.

4. **Requirements file**: Always maintain a `requirements.txt` file to document your project's dependencies.

5. **Python version**: Consider using `pyenv` if you need to manage multiple Python versions for different projects.

## Troubleshooting

### Python version issues

If you encounter issues with Python versions:

```bash
# Check which Python is being used
which python3

# Check Python version
python3 --version

# Ensure Homebrew's Python is in your PATH
echo $PATH | grep -o '/opt/homebrew/bin\|/usr/local/bin'
```

### virtualenv not found

If `virtualenv` command is not found:

```bash
# Reinstall virtualenv
pip3 install --upgrade virtualenv

# Or use python3 -m virtualenv instead
python3 -m virtualenv venv
```

### uv not found

If `uv` command is not found after installation:

```bash
# Check if uv is in your PATH
which uv

# If installed via official installer, ensure cargo/bin is in PATH
export PATH="$HOME/.cargo/bin:$PATH"
```

## Additional Resources

- [Python Official Documentation](https://docs.python.org/3/)
- [virtualenv Documentation](https://virtualenv.pypa.io/)
- [uv Documentation](https://github.com/astral-sh/uv)
- [Homebrew Documentation](https://docs.brew.sh/)

## Summary

1. ✅ Install/update Python via Homebrew: `brew install python`
2. ✅ Install virtualenv: `pip3 install virtualenv`
3. ✅ Install uv: `brew install uv`
4. ✅ Create virtual environment: `virtualenv venv`
5. ✅ Activate virtual environment: `source venv/bin/activate`
6. ✅ Use uv for dependencies: `uv pip install package-name`

Happy coding! 🐍

