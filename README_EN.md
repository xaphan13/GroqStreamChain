# GroqStreamChain

A real-time streaming chat application built with FastAPI, WebSocket, and Groq LLM.

## Features

- 🚀 Real-time streaming responses from AI
- 💬 WebSocket-based chat interface
- 🤖 Powered by Groq LLM (OpenAI-compatible API)
- 🎨 Modern, responsive web interface
- 📱 Mobile-friendly design
- 🔄 Session management with UUID

## Prerequisites

- Python 3.12 or higher
- A Groq API key ([Get one here](https://console.groq.com/keys))

## Installation

```bash
# Clone the repository
git clone https://github.com/your-username/GroqStreamChain.git
cd GroqStreamChain

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
# or with uv:
# uv sync
```

## Configuration

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Or edit `config.py` directly to set `HOST`, `PORT`, and `GROQ_API_KEY`.

## Running the Application

```bash
# With uv (recommended)
uv sync
uv run python -m server

# Or directly
python server.py
```

The application will start at `http://localhost:8000`.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/`      | Web interface |
| WS     | `/ws/chat` | WebSocket chat endpoint |
| GET    | `/health` | Health check |

## Project Structure

```
GroqStreamChain/
├── server.py          # FastAPI app, WebSocket endpoint
├── config.py          # Configuration (HOST, PORT, API keys)
├── system_prompts.py  # System prompt templates
├── pyproject.toml     # Dependencies & project metadata
├── models/
│   └── chat.py        # ChatSession, Message data models
├── services/
│   └── llm_service.py # LLM integration (Groq streaming)
├── static/            # Frontend assets (CSS, JS)
├── templates/
│   └── index.html     # Main page template
└── docs/              # Project documentation
```

## Documentation

For detailed documentation, see the `docs/` folder:

- [Project Structure](docs/01_project_structure.md)
- [Architecture](docs/02_architecture.md)
- [Execution Flow](docs/03_execution_flow.md)
- [Code Quality](docs/04_code_quality.md)
- [Optimization Roadmap](docs/05_optimization_roadmap.md)
- [Frontend Report](docs/06_frontend_report.md)

## License

This project is licensed under the MIT License.
