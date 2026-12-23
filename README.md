# Complete Python Development Environment Setup Guide 🐍

## From Python Installation to Jupyter Notebook Using uv

This guide explains how to install and configure a complete Python development environment on Windows.

It covers Python, Visual Studio Code (VS Code), uv, Jupyter Notebook, virtual environments, ipykernel, and creating a Python project using `uv init`.

---

# 1. Project Objective

The objective is to install and configure a Python development environment and execute our first Python program.

By completing this setup, we will learn:

1. How to install Python.
2. How to install and configure VS Code.
3. How to install Python and Jupyter extensions.
4. How to install and use uv.
5. How to initialize a Python project.
6. How to create a virtual environment.
7. How to install ipykernel.
8. How to configure Jupyter Notebook.
9. How to understand `pyproject.toml`.
10. How to execute Python code.

---

# 2. Understanding the Tools

Before installation, let's understand what each tool does.

| Tool | What is it? | Why do we use it? |
|---|---|---|
| Python | Programming language | To write and execute programs |
| VS Code | Code editor | To write, edit and manage code |
| Python Extension | VS Code extension | To enable Python development |
| Jupyter Extension | VS Code extension | To create and execute notebooks |
| uv | Python project and package manager | To manage projects and dependencies |
| .venv | Virtual environment | To isolate project dependencies |
| Jupyter Notebook | Interactive coding environment | To execute code cell by cell |
| ipykernel | Python kernel package | To connect Python with Jupyter |
| pyproject.toml | Project configuration file | To store project information and dependencies |
| uv.lock | Dependency lock file | To record resolved dependency versions |

## 2.1 Python

Python is a programming language used to communicate instructions to a computer.

Example:

```python
print("Hello World")
```

Output:

```text
Hello World
```

Python is used for:

- Web development
- Software development
- Data analysis
- Artificial Intelligence
- Machine Learning
- Automation
- Backend development

Official website:

https://www.python.org/downloads/

## 2.2 Visual Studio Code (VS Code)

VS Code is a code editor developed by Microsoft.

Think of it as a digital workspace where programmers write, edit, organize and execute their code.

We use VS Code to:

- Write Python programs.
- Create project folders.
- Open the terminal.
- Create Jupyter Notebooks.
- Manage project files.
- Work with Git and GitHub.
- Debug Python programs.

Official website:

https://code.visualstudio.com/

## 2.3 uv

uv is a Python project and package management tool.

Think of uv as a project manager that helps us create Python projects, manage dependencies and configure virtual environments.

We use uv to:

- Initialize Python projects.
- Create virtual environments.
- Install packages.
- Manage dependencies.
- Synchronize project environments.

Official website:

https://docs.astral.sh/uv/

## 2.4 Virtual Environment (.venv)

A virtual environment is an isolated Python environment created for a particular project.

Imagine that you have two projects:

- Project A requires Package Version 1.
- Project B requires Package Version 2.

If both projects use the same environment, package conflicts may occur.

A virtual environment helps keep their dependencies separate.

We commonly name this environment:

```text
.venv
```

Why do we use it?

- To isolate project dependencies.
- To avoid package conflicts.
- To maintain separate project environments.
- To make projects easier to reproduce.

## 2.5 Jupyter Notebook

Jupyter Notebook is an interactive coding environment.

It allows us to write and execute Python code in separate blocks called cells.

Example:

Cell 1:

```python
print("Hello Python")
```

Cell 2:

```python
print("Welcome to programming")
```

We can execute each cell independently.

Notebook files use the `.ipynb` extension.

## 2.6 ipykernel

ipykernel connects a Python environment to Jupyter Notebook.

Think of Jupyter Notebook as a classroom and the Python kernel as the engine that executes instructions.

We install ipykernel so that our Python virtual environment can work as a Jupyter Notebook kernel.

---

# 3. Installation Process

We will install and configure everything in this order:

1. Install Python.
2. Verify Python installation.
3. Install VS Code.
4. Install Python and Jupyter extensions.
5. Install uv.
6. Verify uv installation.
7. Create a Python project.
8. Create a virtual environment.
9. Install ipykernel.
10. Create a Jupyter Notebook.
11. Select the correct Python kernel.
12. Verify project configuration.

---

# 4. Step 1 – Install Python

### Step 1: Open the Python Website

Visit:

https://www.python.org/downloads/

Download a current stable Python 3 release compatible with your Windows system.

### Step 2: Run the Installer

Open the downloaded installer.

On Windows, select:

**Add Python to PATH**

Then click Install Now.

Wait for the installation to complete.

### Step 3: Verify Python Installation

Open Windows PowerShell or Command Prompt.

Execute:

```powershell
python --version
```

Expected output:

```text
Python 3.x.x
```

The exact version depends on the version installed.

You can also execute:

```powershell
py --version
```

This checks Python through the Windows Python launcher, if available.

### Step 4: Verify pip

Execute:

```powershell
python -m pip --version
```

pip is Python's package installer.

It helps install third-party Python packages.

**Why do we install Python?**

Because Python is the programming language we want to learn and use to build applications.

---

# 5. Step 2 – Install Visual Studio Code

### Step 1: Download VS Code

Visit:

https://code.visualstudio.com/

Download the Windows installer.

### Step 2: Install VS Code

Run the downloaded installer.

Follow the installation instructions.

After installation, open Visual Studio Code.

### Step 3: Install Python Extension

Inside VS Code:

1. Open Extensions.
2. Search for Python.
3. Select the Python extension published by Microsoft.
4. Click Install.

The Python extension provides Python language support, interpreter selection and debugging features.

### Step 4: Install Jupyter Extension

Inside VS Code:

1. Open Extensions.
2. Search for Jupyter.
3. Select the Jupyter extension published by Microsoft.
4. Click Install.

The Jupyter extension allows us to create and execute notebooks inside VS Code.

### Step 5: Verify Python in VS Code

Open:

Terminal → New Terminal

Execute:

```powershell
python --version
```

If the Python version appears, VS Code's terminal can access Python.

---

# 6. Step 3 – Install uv

Now we will install uv.

uv will help us create and manage Python projects.

### Step 1: Open PowerShell

Open Windows PowerShell.

### Step 2: Execute the Installation Command

For Windows PowerShell, execute:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

This command downloads and runs the official uv installation script.

### Understanding the Command

- `powershell` starts a PowerShell process.
- `-ExecutionPolicy ByPass` allows the installer script to run under a temporary execution-policy setting for that process.
- `irm` means Invoke-RestMethod. It retrieves content from a URL.
- The URL points to the official uv installation script.
- `iex` means Invoke-Expression. It executes the retrieved script.

**Important:** Only run installation scripts from trusted official sources.

### Step 3: Restart the Terminal

Close the existing terminal and open a new PowerShell terminal.

This helps Windows recognize the updated PATH.

### Step 4: Verify uv Installation

Execute:

```powershell
uv --version
```

Expected output:

```text
uv 0.x.x
```

The exact version depends on the installed release.

If the version appears, uv is installed successfully.

---

# 7. Step 4 – Create a Main Python Projects Folder

For better organization, create a folder where you will keep your Python projects.

Example:

```text
D:\Python-Learning
```

You can create this folder manually using Windows File Explorer.

### Open the Folder in VS Code

1. Open VS Code.
2. Select File → Open Folder.
3. Choose `D:\Python-Learning`.
4. Open Terminal → New Terminal.

Make sure the terminal is inside the `Python-Learning` folder.

---

# 8. Step 5 – Initialize a Python Project Using uv

Now we will create our first Python project.

Execute:

```powershell
uv init python-first-notebook
```

### Understanding the Command

- `uv` calls the uv tool.
- `init` initializes a new Python project.
- `python-first-notebook` is the project folder name.

### What Happens?

uv creates a new folder:

```text
python-first-notebook
```

It also creates initial project files.

Example:

```text
python-first-notebook/
│
├── .python-version
├── main.py
├