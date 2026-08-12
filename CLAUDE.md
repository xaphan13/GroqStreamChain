# Claude AI Guidelines — GroqStreamChain

## Project Overview

**GroqStreamChain** is a real-time streaming chat application built with FastAPI, WebSocket, and Groq LLM. It provides a modern web interface for AI conversations with streaming responses.

- **Language**: Python 3.12+
- **Framework**: FastAPI + WebSocket
- **LLM**: Groq (via OpenAI-compatible API)
- **Frontend**: Vanilla JS + Jinja2 templates
- **Package Manager**: uv (pyproject.toml)

## Repository Structure

```
GroqStreamChain/
├── server.py          # FastAPI app, WebSocket endpoint
├── config.py          # Configuration (HOST, PORT, API keys)
├── system_prompts.py  # System prompt templates
├── pyproject.toml     # Dependencies & project metadata
├── requirements.txt   # Legacy pip requirements
├── models/
│   └── chat.py        # ChatSession, Message data models
├── services/
│   └── llm_service.py # LLM integration (Groq streaming)
├── static/            # Frontend assets (CSS, JS)
├── templates/
│   └── index.html     # Main page template
└── docs/              # Project documentation (see below)
```

## Documentation (`docs/`)

**Always check `docs/` first** before implementing changes or answering architecture questions. This folder contains:

| File | Content |
|------|---------|
| `01_project_structure.md` | Detailed project structure and module overview |
| `02_architecture.md` | System architecture, data flow, component interactions |
| `03_execution_flow.md` | Request/response flow, WebSocket lifecycle |
| `04_code_quality.md` | Coding conventions and quality standards |
| `05_optimization_roadmap.md` | Performance improvements and planned optimizations |
| `06_frontend_report.md` | Frontend implementation details |

**Do NOT scan the entire project** — refer to `docs/` for architectural context first.

## Key Technical Details

### Dependencies
- FastAPI, Uvicorn (ASGI server)
- Groq SDK (LLM provider)
- OpenAI SDK (Groq is OpenAI-compatible)
- Jinja2 (templating)
- WebSockets

### Configuration
- All config in `config.py`: HOST, PORT, GROQ_API_KEY
- `.env` file support via standard Python patterns

### Running the Project
```bash
# With uv (recommended)
uv sync
uv run python -m server

# Or directly
python server.py
```

### API Endpoints
- `GET /` — Web interface
- `WS /ws/chat` — WebSocket chat endpoint
- `GET /health` — Health check

## Coding Guidelines

1. **Type hints** — Use throughout all Python code
2. **Logging** — Use `logging` module, not `print`
3. **Async/await** — Prefer async for I/O operations
4. **Error handling** — Graceful errors, never crash the server
5. **Naming** — snake_case for functions/variables, PascalCase for classes
6. **Imports** — Grouped: stdlib → third-party → local

## Claude-Specific Instructions

- Follow the guidelines in `AGENTS.md` as the baseline
- When modifying code, always consider the streaming architecture
- WebSocket connections handle real-time bidirectional communication
- LLM responses are streamed via JSON chunks through WebSocket
