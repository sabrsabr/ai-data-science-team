# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

AI Data Science Team — a Python library of LangChain/LangGraph agents for data science workflows, plus a flagship Streamlit app called **AI Pipeline Studio**. See `README.md` for full details.

### Running the app

```bash
streamlit run apps/ai-pipeline-studio-app/app.py --server.port 8501 --server.headless true
```

The app requires an LLM backend to process AI requests. Set `OPENAI_API_KEY` as an environment variable or enter it in the sidebar. Alternatively, select "Ollama" as the LLM provider in the sidebar (Ollama must be running locally).

Without an LLM key, the app still launches and you can load/preview data, but AI agent features (chat, pipeline steps) will not function.

### Key caveats

- `IPython` is a runtime dependency not listed in `requirements.txt`. The update script installs it alongside the editable package.
- No formal linting tools (flake8, ruff, pylint, mypy) or test suites (pytest) are configured in the repo. Syntax can be checked with `python3 -m py_compile <file>`.
- The `~/.local/bin` directory must be on `PATH` for `streamlit` and other CLI tools installed via `pip install --user`.
- Sample datasets live in `/workspace/data/` (CSV files + `northwind.db` SQLite database). The app can load sample Telco churn data via a sidebar checkbox.
- Additional demo apps exist under `apps/` — see `README.md` for the list.
