# Microsoft Agent Framework Chat App

AI chat application built with Microsoft Agent Framework, GitHub Models, MCP, tool calling, and conversation memory, using the chat interfaces.

- [Microsoft Agent Framework Chat App](#microsoft-agent-framework-chat-app)
  - [Features](#features)
  - [Tech Stack](#tech-stack)
  - [Project Structure](#project-structure)
  - [Core Capabilities](#core-capabilities)
    - [Conversation Memory](#conversation-memory)
    - [Tool Calling](#tool-calling)
    - [MCP Integration](#mcp-integration)
    - [GitHub Models](#github-models)
  - [License](#license)

## Features

- Conversational AI chat interface
- Microsoft Agent Framework integration
- GitHub Models support
- Conversation memory
- Tool calling support
- MCP (Model Context Protocol) integration
- Modular and extensible architecture

## Tech Stack

- Python 3.14.5
- Microsoft Agent Framework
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

## Core Capabilities

### Conversation Memory

Maintains chat context across interactions.

### Tool Calling

Supports external tools such as weather APIs and custom functions.

### MCP Integration

Implements Model Context Protocol for structured AI-agent communication.

### GitHub Models

Uses GitHub-hosted AI models for inference.

## License

MIT License
