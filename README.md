# Agent Framework Chainlit App

AI chat application built with Microsoft Agent Framework, Chainlit, GitHub Models, MCP, and tool calling.

## Features

* Conversational AI chat interface with Chainlit
* Microsoft Agent Framework integration
* GitHub Models support
* Conversation memory
* Tool calling support
* MCP (Model Context Protocol) integration
* Modular and extensible architecture

## Tech Stack

* Python
* Microsoft Agent Framework
* Chainlit
* GitHub Models
* MCP
* AsyncIO

## Project Structure

```bash
.
├── app.py
├── agents/
├── tools/
├── mcp/
├── requirements.txt
├── .env.example
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone <repo-url>
cd agent-framework-chainlit-app
```

### 2. Create Virtual Environment

```bash
python -m venv .venv
```

Activate the environment:

#### macOS / Linux

```bash
source .venv/bin/activate
```

#### Windows

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file:

```bash
cp .env.example .env
```

Add your GitHub token:

```env
GITHUB_TOKEN=your_token_here
```

## Run the Application

```bash
chainlit run app.py -w
```

Application will start at:

```bash
http://localhost:8000
```

## Core Capabilities

### Conversation Memory

Maintains chat context across interactions.

### Tool Calling

Supports external tools such as weather APIs and custom functions.

### MCP Integration

Implements Model Context Protocol for structured AI-agent communication.

### GitHub Models

Uses GitHub-hosted AI models for inference.

## Future Improvements

* Multi-agent orchestration
* RAG integration
* Authentication
* Persistent database memory
* Docker deployment
* Streaming responses

## License

MIT License
