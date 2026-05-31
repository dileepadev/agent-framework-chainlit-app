# Microsoft Agent Framework Chainlit App

AI chat application built with Microsoft Agent Framework, Chainlit, GitHub Models, MCP, and tool calling.

- [Microsoft Agent Framework Chainlit App](#microsoft-agent-framework-chainlit-app)
  - [Features](#features)
  - [Tech Stack](#tech-stack)
  - [Project Structure](#project-structure)
  - [Getting Started](#getting-started)
  - [Core Capabilities](#core-capabilities)
    - [Conversation Memory](#conversation-memory)
    - [Tool Calling](#tool-calling)
    - [MCP Integration](#mcp-integration)
    - [GitHub Models](#github-models)
  - [Future Improvements](#future-improvements)
  - [License](#license)

## Features

- Conversational AI chat interface with Chainlit
- Microsoft Agent Framework integration
- GitHub Models support
- Conversation memory
- Tool calling support
- MCP (Model Context Protocol) integration
- Modular and extensible architecture

## Tech Stack

- Python 3.14.5
- Microsoft Agent Framework
- Chainlit
- GitHub Models
- MCP
- AsyncIO
- uv (recommended package manager)

## Project Structure

```bash
.
├── app.py
├── agents/
├── tools/
├── mcp/
├── requirements.txt
├── pyproject.toml
├── .env.example
└── README.md
```

## Getting Started

- [Clone and run the existing project](docs/getting-started-existing-project.md)
- [Create a new project from scratch](docs/getting-started-new-project.md)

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

- Multi-agent orchestration
- RAG integration
- Authentication
- Persistent database memory
- Docker deployment
- Streaming responses

## License

MIT License
