# Repo conventions

- One folder per phase; each has its own README (what I built, what I measured, what I learned).
- Python 3.12+, managed with uv. Add packages with `uv add`, run with `uv run`.
- Model access goes through the OpenAI Python SDK, configured by LLM_BASE_URL, LLM_API_KEY and LLM_MODEL.
- Default local model: gpt-oss:20b via Ollama at http://localhost:11434/v1.
- I'm learning: when I ask for help, explain the why, and leave core logic (API calls, retrieval,
  training loops) for me to write unless I ask you to.
- Never commit API keys or .env files.
