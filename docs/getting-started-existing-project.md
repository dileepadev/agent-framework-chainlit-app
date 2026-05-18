# Getting Started - Clone and Run Existing Project

- [Getting Started - Clone and Run Existing Project](#getting-started---clone-and-run-existing-project)
  - [1. Clone the Repository](#1-clone-the-repository)
  - [2. Setup Environment](#2-setup-environment)
    - [Using uv (Recommended)](#using-uv-recommended)
    - [Without uv](#without-uv)
  - [3. Configure Environment Variables](#3-configure-environment-variables)
  - [4. Run the Application](#4-run-the-application)

## 1. Clone the Repository

```bash
git clone <repo-url>
cd agent-framework-chainlit-app
```

## 2. Setup Environment

### Using uv (Recommended)

Install Python 3.14.5:

```bash
uv python install 3.14.5
```

Create virtual environment:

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

Install dependencies:

If using `requirements.txt`:

```bash
uv pip install -r requirements.txt
```

If using `pyproject.toml`:

```bash
uv sync
```

### Without uv

Create virtual environment:

```bash
# macOS / Linux
python3.14 -m venv .venv
```

```powershell
# Windows
py -3.14 -m venv .venv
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

Install dependencies:

```bash
pip install -r requirements.txt
```

## 3. Configure Environment Variables

Create a `.env` file:

```bash
cp .env.example .env
```

Add your GitHub token:

```env
GITHUB_TOKEN=your_token_here
```

## 4. Run the Application

```bash
chainlit run app.py -w
```

Application will start at `http://localhost:8000`.
