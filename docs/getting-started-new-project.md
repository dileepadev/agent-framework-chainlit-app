# Getting Started - Create a New Project

- [Getting Started - Create a New Project](#getting-started---create-a-new-project)
  - [Using uv (Recommended)](#using-uv-recommended)
    - [1. Initialize Project](#1-initialize-project)
    - [2. Create Virtual Environment](#2-create-virtual-environment)
    - [3. Install Dependencies](#3-install-dependencies)
  - [Without uv](#without-uv)
    - [1. Create Project Directory](#1-create-project-directory)
    - [2. Create and Activate Virtual Environment](#2-create-and-activate-virtual-environment)
      - [macOS / Linux - create](#macos--linux---create)
      - [Windows - create](#windows---create)
      - [macOS / Linux - activate](#macos--linux---activate)
      - [Windows - activate](#windows---activate)
    - [3. Install Packages](#3-install-packages)
    - [4. Freeze Dependencies](#4-freeze-dependencies)
  - [Run the Application](#run-the-application)

## Using uv (Recommended)

### 1. Initialize Project

```bash
uv init --python 3.14.5 agent-framework-chainlit-app
cd agent-framework-chainlit-app
```

### 2. Create Virtual Environment

```bash
uv venv --python 3.14.5
```

Activate environment:

```bash
# macOS / Linux
source .venv/bin/activate
```

```powershell
# Windows
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
uv add chainlit
uv add python-dotenv
```

Optional dependencies:

```bash
uv add mcp
uv add openai
```

## Without uv

### 1. Create Project Directory

```bash
mkdir agent-framework-chainlit-app
cd agent-framework-chainlit-app
```

### 2. Create and Activate Virtual Environment

#### macOS / Linux - create

```bash
python3.14 -m venv .venv
```

#### Windows - create

```powershell
py -3.14 -m venv .venv
```

#### macOS / Linux - activate

```bash
source .venv/bin/activate
```

#### Windows - activate

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install Packages

```bash
pip install chainlit python-dotenv
```

Optional dependencies:

```bash
pip install mcp openai
```

### 4. Freeze Dependencies

```bash
pip freeze > requirements.txt
```

## Run the Application

```bash
chainlit run app.py -w
```

Application will start at `http://localhost:8000`.
