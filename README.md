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
├── pyproject.toml
└── README.md
```

The exact files may vary depending on the uv version and project options.

### Enter the Project Folder

Execute:

```powershell
cd python-first-notebook
```

`cd` means Change Directory.

It moves the terminal into the project folder.

**Important:** Run the remaining project commands from inside this folder.

---

# 9. Step 6 – Create the Virtual Environment

Now we will create the project's virtual environment.

Execute:

```powershell
uv sync
```

### What Does uv sync Do?

`uv sync` synchronizes the project environment with the dependencies defined in the project configuration and lock file.

If the project does not already have a virtual environment, uv creates one.

The environment is generally created inside:

```text
.venv
```

### What Happens Behind the Scenes?

1. uv checks the project configuration.
2. uv checks the dependencies.
3. uv creates the virtual environment if required.
4. uv synchronizes the required packages.

### Verify the Virtual Environment

Open your project folder in VS Code.

You should see:

```text
.venv
```

Inside the folder, Windows environments generally contain:

```text
.venv/
│
├── Include/
├── Lib/
├── Scripts/
└── pyvenv.cfg
```

The exact internal structure may vary.

### Why Do We Need .venv?

- It isolates project dependencies.
- It helps prevent package conflicts.
- It maintains separate environments for different projects.

We do not need to create `.venv` manually. The `uv sync` command creates and manages it.

---

# 10. Step 7 – Install ipykernel

Now we will install ipykernel.

Make sure your terminal is inside:

`python-first-notebook`

Execute:

```powershell
uv add ipykernel
```

### Understanding the Command

- `uv` calls the uv tool.
- `add` adds a dependency to the project.
- `ipykernel` is the package we want to install.

### What Happens After Executing This Command?

1. uv adds ipykernel to the project dependencies.
2. uv installs ipykernel into the project environment.
3. pyproject.toml is updated.
4. uv.lock is updated.

### Why Do We Need ipykernel?

We need ipykernel to connect our project's Python environment with Jupyter Notebook.

It allows Jupyter Notebook to execute code using our project's virtual environment.

---

# 11. Step 8 – Understand pyproject.toml

This is one of the most important files in our Python project.

Open VS Code.

In the Explorer panel, locate:

```text
pyproject.toml
```

Click to open it.

### What Is pyproject.toml?

It is the Python project configuration file.

It stores information such as:

- Project name.
- Project version.
- Python version requirements.
- Project dependencies.

After executing:

```powershell
uv add ipykernel
```

You should find ipykernel listed in the dependencies.

### Example pyproject.toml

Your file may look similar to this:

```toml
[project]
name = "python-first-notebook"
version = "0.1.0"
description = "My first Python notebook project"
readme = "README.md"
requires-python = ">=3.12"
dependencies = [
    "ipykernel>=6.0.0",
]
```

**Note:** This is an illustrative example. Your actual Python version requirement and ipykernel version may be different.

### Understanding Each Section

| Field | Meaning |
|---|---|
| `[project]` | Defines the project metadata section |
| `name` | Name of the Python project |
| `version` | Current project version |
| `description` | Short explanation of the project |
| `readme` | Project documentation file |
| `requires-python` | Python version requirement |
| `dependencies` | External packages required by the project |

### Why Is pyproject.toml Important?

Imagine another developer wants to run our project.

They can inspect the project configuration to understand which dependencies are required.

They can then execute:

```powershell
uv sync
```

uv will synchronize the environment using the project configuration and lock file.

---

# 12. Step 9 – Understand uv.lock

`uv.lock` is the dependency lock file.

It records the resolved dependency versions for the project.

Why is it important?

It helps maintain consistent dependency versions when the project is installed on another computer.

**Remember:**

- `pyproject.toml` declares project dependencies.
- `uv.lock` records the resolved dependency versions.

Both files should generally be included when sharing this project.

---

# 13. Step 10 – Create a Jupyter Notebook

Now our Python environment is ready.

Let's create our first notebook.

### Step 1: Open VS Code

Make sure your project folder is open.

### Step 2: Create a New Notebook

Press:

```text
Ctrl + Shift + P
```

Search:

```text
Create: New Jupyter Notebook
```

Select the option.

### Step 3: Save the Notebook

Save it inside your project folder.

File name:

```text
first_notebook.ipynb
```

### Step 4: Select the Python Kernel

Open the notebook.

At the top-right corner, click:

Select Kernel

Then:

1. Select Python Environments.
2. Find your project environment.
3. Select the Python interpreter inside `.venv`.

On Windows, the interpreter path generally looks like:

```text
.venv\Scripts\python.exe
```

### Why Do We Select This Kernel?

Because we want Jupyter Notebook to execute code using our project's virtual environment.

This ensures that the notebook uses the dependencies installed for this project.

---

# 14. Step 11 – Verify the Jupyter Notebook Environment

Create a temporary notebook cell.

Execute:

```python
import sys

print(sys.executable)
```

### Understanding the Code

`import sys`

Imports Python's built-in sys module.

`sys.executable`

Returns the path of the Python interpreter currently executing the notebook.

`print()`

Displays the interpreter path.

### Expected Result

The output should point to the Python interpreter inside your project:

```text
D:\Python-Learning\python-first-notebook\.venv\Scripts\python.exe
```

Your actual path will depend on where you created the project.

This confirms that the notebook is using your project's virtual environment.

You can remove this temporary verification cell before submitting the assignment if you want to keep only the four required assignment cells.

---

# 15. Step 12 – Run Your First Python Program

Create a new notebook cell.

Write:

```python
print("Hello Python")
```

Execute the cell using:

`Shift + Enter`

Expected output:

```text
Hello Python
```

Congratulations!

Your Python environment, VS Code, uv, virtual environment, and Jupyter Notebook are configured.

You have successfully executed your first Python program.

---

# 16. Final Project Folder Structure

Your project should look similar to this:

```text
Python-Learning/
│
└── python-first-notebook/
    │
    ├── .venv/
    │
    ├── first_notebook.ipynb
    │
    ├── main.py
    │
    ├── pyproject.toml
    │
    ├── uv.lock
    │
    ├── README.md
    │
    ├── .gitignore
    │
    └── .python-version
```

Some generated files may differ depending on your uv version and project configuration.

### Important Files

| File | Purpose |
|---|---|
| `.venv/` | Local virtual environment |
| `first_notebook.ipynb` | Main Jupyter Notebook |
| `main.py` | Starter Python file |
| `pyproject.toml` | Project configuration and dependencies |
| `uv.lock` | Locked dependency versions |
| `README.md` | Project documentation |
| `.gitignore` | Files excluded from Git |
| `.python-version` | Python version configuration |

**Important:** Do not upload the `.venv` folder to GitHub. It contains your local environment and can be recreated using the project configuration.

---

# 17. Complete Command Reference

Keep these commands handy.

### Check Python

```powershell
python --version
```

### Check pip

```powershell
python -m pip --version
```

### Check uv

```powershell
uv --version
```

### Initialize a Project

```powershell
uv init python-first-notebook
```

### Enter the Project Folder

```powershell
cd python-first-notebook
```

### Create and Synchronize the Virtual Environment

```powershell
uv sync
```

### Add ipykernel

```powershell
uv add ipykernel
```

### Synchronize Dependencies Again

```powershell
uv sync
```

### Open the Current Folder in VS Code

```powershell
code .
```

This command works when the VS Code command-line launcher is available in PATH.

---

# 18. Troubleshooting

## Problem 1: Python Is Not Recognized

Possible reasons:

- Python installation did not complete.
- Python was not added to PATH.
- Terminal was not restarted.

Solutions:

1. Verify Python installation.
2. Close and reopen PowerShell.
3. Check the PATH configuration.
4. Try `py --version` if the Windows Python launcher is installed.

## Problem 2: uv Is Not Recognized

Possible reasons:

- Installation did not complete.
- Terminal was not restarted.
- uv executable location is not in PATH.

Solutions:

1. Close and reopen the terminal.
2. Verify uv installation.
3. Check the official uv installation instructions.

## Problem 3: .venv Folder Is Missing

Solutions:

1. Confirm that the terminal is inside the project folder.
2. Execute:

```powershell
uv sync
```

3. Check whether the command reports an error.

## Problem 4: Jupyter Cannot Find the .venv Kernel

Solutions:

1. Confirm that ipykernel is installed.
2. Execute:

```powershell
uv add ipykernel
```

3. Reopen the notebook kernel selector.
4. Select Python Environments.
5. Select `.venv\Scripts\python.exe`.

## Problem 5: ipykernel Is Missing in pyproject.toml

Solutions:

1. Confirm that you are inside the correct project folder.
2. Execute:

```powershell
uv add ipykernel
```

3. Reopen `pyproject.toml`.
4. Check the dependencies section.

---

# 19. Final Verification Checklist

## Python Installation

- [ ] Python is installed.
- [ ] `python --version` works.
- [ ] Python is accessible from VS Code terminal.

## VS Code Setup

- [ ] VS Code is installed.
- [ ] Python extension is installed.
- [ ] Jupyter extension is installed.

## uv Setup

- [ ] uv is installed.
- [ ] `uv --version` works.
- [ ] Python project is initialized using `uv init`.

## Virtual Environment

- [ ] `.venv` folder is created.
- [ ] `uv sync` completes successfully.
- [ ] The environment belongs to the correct project.

## ipykernel Setup

- [ ] `uv add ipykernel` completes successfully.
- [ ] ipykernel appears in `pyproject.toml`.
- [ ] `uv.lock` is generated or updated.

## Jupyter Notebook

- [ ] Notebook is created.
- [ ] Notebook is saved as `first_notebook.ipynb`.
- [ ] Correct `.venv` kernel is selected.
- [ ] Verification using `sys.executable` points to `.venv`.
- [ ] First Python program executes successfully.

## GitHub Preparation

- [ ] `.venv` is excluded through `.gitignore`.
- [ ] `first_notebook.ipynb` is ready to upload.
- [ ] `pyproject.toml` is ready to upload.
- [ ] `uv.lock` is ready to upload.
- [ ] `README.md` is included.

---

# 20. Official Documentation

Use these official resources for installation instructions and troubleshooting.

| Resource | Link |
|---|---|
| Python Downloads | https://www.python.org/downloads/ |
| Visual Studio Code | https://code.visualstudio.com/ |
| Python in VS Code | https://code.visualstudio.com/docs/python/python-tutorial |
| Jupyter Notebooks in VS Code | https://code.visualstudio.com/docs/datascience/jupyter-notebooks |
| uv Documentation | https://docs.astral.sh/uv/ |
| uv Installation | https://docs.astral.sh/uv/getting-started/installation/ |
| uv Project Guide | https://docs.astral.sh/uv/guides/projects/ |
| uv Jupyter Guide | https://docs.astral.sh/uv/guides/integration/jupyter/ |

---

# 21. Learning Outcome

After completing this setup, I should be able to explain:

1. What Python is and how to verify its installation.
2. What VS Code does.
3. Why Python and Jupyter extensions are required.
4. What uv is and why we use it.
5. What `uv init` does.
6. What a virtual environment is.
7. Why we use `.venv`.
8. What `uv sync` does.
9. Why we install ipykernel.
10. What information is stored in `pyproject.toml`.
11. What information is stored in `uv.lock`.
12. How to select the project's `.venv` as the Jupyter kernel.
13. How to execute Python code inside Jupyter Notebook.

## Final Note

This environment setup is the foundation for learning Python programming.

As I continue learning, I will use this environment to practise:

- Python fundamentals
- Data structures
- Conditional statements
- Loops
- Functions
- Object-oriented programming
- File handling
- Automation
- Data analysis
- Artificial Intelligence
- Machine Learning

**Learning approach:** Understand the concept → Write the code → Execute it → Practise problems → Build projects.

---

**Project:** Python First Notebook  
**Programming Language:** Python  
**Development Environment:** VS Code  
**Project Manager:** uv  
**Notebook Environment:** Jupyter  
**Virtual Environment:** .venv  
**Kernel:** ipykernel  
**Status:** Initial Environment Setup