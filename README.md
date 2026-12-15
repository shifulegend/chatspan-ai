<h1 align="center"><img src="docs/assets/banner.png" alt="ChatSpan AI: Long chats that never forget" width="680"></h1>
<p align="center"><b>Long chats that never forget.</b> ChatSpan AI is a self-hosted chat app for any OpenAI-compatible model. When a chat gets long, it sums up the older part and keeps every original word, so it can still find the detail you mentioned an hour ago.</p>
<p align="center"><a href="https://github.com/shifulegend/chatspan-ai/actions/workflows/ci.yml"><img src="https://github.com/shifulegend/chatspan-ai/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm--Strict--1.0.0-blue.svg" alt="License: PolyForm Strict 1.0.0"></a> <a href="pyproject.toml"><img src="https://img.shields.io/badge/python-3.11%2B-blue.svg" alt="Python 3.11+"></a></p>
<p align="center"><a href="#why">Why</a> · <a href="#features">Features</a> · <a href="#quickstart">Quickstart</a> · <a href="#configuration">Configuration</a> · <a href="docs/api.md">API</a></p>
<img src="docs/assets/hero-ui.png" alt="ChatSpan AI web interface showing the session sidebar, a multi-turn conversation with per-message token counts, and the context meter." width="2560" height="1600">

## Why

Long AI chats hit token limits, blur details, or force restarts. ChatSpan AI keeps one continuous thread going:

| Where chats break | How ChatSpan AI fixes it |
| --- | --- |
| Threads hit the limit and refuse the next turn | **Sums up** older turns into a short summary with topic notes before the chat runs out of room, and keeps every original turn saved |
| Summaries blur character names, rules, or numbers | **Recall** finds related earlier turns before each reply, and the model can search the full chat log when it needs more |
| Overflow errors catch you off guard mid-session | **Live context meter** measures every message and warns before compaction |

One app for Windows, macOS and Linux that runs on your own computer. Your chats are saved there, with nothing else to set up.

## How it never forgets

1. It watches how full the chat is.
2. When the chat is nearly full, it sums up older turns and deletes nothing.
3. Before each reply, it finds related old details on its own.
4. The model can search further, and you can read every word with View transcript.
5. Recall works by searching, so now and then it can miss a passage, but every word stays in the chat log.

## Features

- **Compaction:** when a chat reaches 90% of the model's context window (adjustable), older turns become a short summary, up to the last 5 exchanges stay word for word (adjustable), and every original turn stays saved for recall.
- **Recall:** before each reply, it searches earlier turns by meaning, exact words or close spelling, and adds the few best matches. The model can also search the full chat log itself when it needs more.
- **Living State:** keeps facts like stats, checklists and notes outside the chat history, so compaction never drops them. The model suggests updates after each reply.
- **First Prompt:** Attaches reusable opening context (with `{{user}}` variables) or lets the assistant speak first.
- **Multi-agent workflow (experimental):** Routes a message across a custom roster of models in fixed or router-selected order.
- **Files, images & web search:** Reads PDF, Word, Excel, code, text, and images (inlining small files, indexing large ones), plus DuckDuckGo, Tavily, Brave, or SearXNG search.
- **Web UI + API:** Serves a keyboard-accessible web app and streaming HTTP API (REST + Server-Sent Events).

See [docs/features.md](docs/features.md) for details, or [docs/api.md](docs/api.md) for API usage.

## Install on Windows, macOS or Linux (beta)

Download from the [latest release](https://github.com/shifulegend/chatspan-ai/releases/latest). The Mac file is only in numbered versions (like `v0.1.0b3`), so Mac users take it from the newest one on the [releases page](https://github.com/shifulegend/chatspan-ai/releases):

- **Windows:** run `ChatSpan-AI-Setup-<version>.exe`. It installs to `C:\Program Files\ChatSpan AI` and adds Start menu and desktop shortcuts. The installer also offers "only for me" (no admin rights).
- **Debian, Ubuntu and derivatives:** `sudo apt install ./chatspan-ai_<version>_amd64.deb`, then start **ChatSpan AI** from your app menu or run `chatspan-ai`. It installs to `/opt/chatspan-ai`.
- **macOS (Apple Silicon, M1 or newer; no Intel build yet):** open `ChatSpan-AI-macOS-arm64.dmg` and drag **ChatSpan AI** into **Applications**. It is built for macOS 11 or newer and tested on macOS 15. The app is not registered with Apple yet, so the first time you open it macOS says it can't verify it: click **Done**, open **System Settings → Privacy & Security**, scroll to **Security**, click **Open Anyway** next to ChatSpan AI (the button stays for about an hour), then confirm with **Open Anyway** and your password or Touch ID. After that it opens normally. See [packaging/macos/README.md](packaging/macos/README.md).
- **Other Linux (x86_64), no root:** `curl -fsSL https://github.com/shifulegend/chatspan-ai/releases/latest/download/install-linux.sh | sh` installs under `~/.local/share/chatspan-ai`.

Your chats and settings live in your user data folder (`%LOCALAPPDATA%\ChatSpanAI` on Windows, `~/Library/Application Support/ChatSpanAI` on macOS, `~/.local/share/chatspan-ai` on Linux), never in the install folder, so upgrading or uninstalling does not touch them. A new install starts with an empty database. Prefer to run from source? See the Quickstart below.

## Quickstart

**Prerequisites:** `Python 3.11+`, `Git`, [`uv`](https://docs.astral.sh/uv/) (or `pip`), and an OpenAI-compatible API key or local endpoint (Ollama, llama.cpp, OpenRouter, Gemini, OpenAI).
```bash
git clone https://github.com/shifulegend/chatspan-ai.git
cd chatspan-ai
cp .env.example .env             # Windows PowerShell: Copy-Item .env.example .env
uv sync
uv run chatspan
```

Open <http://127.0.0.1:24287> and add a provider under **More → Provider → Add provider…** (⋯ menu), or set `OPENAI_API_KEY` in `.env`. For a standalone desktop window, run `uv sync --extra desktop && uv run chatspan-desktop`.

> [!TIP]
> For Ollama, use `http://localhost:11434/v1`, pull an embedding model (`ollama pull nomic-embed-text`), and set `DEFAULT_EMBEDDING_MODEL=nomic-embed-text` in `.env`.

<details>
<summary><b>Alternative install (<code>pip</code> &amp; Docker)</b></summary>

- **With `pip`:** `python -m venv .venv && pip install -e . && chatspan` (activate `.venv` first).
- **With Docker:** Set `OPENAI_API_KEY` or `APP_ACCESS_TOKEN` in `.env` (non-loopback hosts disable UI provider edits unless `APP_ACCESS_TOKEN` is set), keep `APP_HOST` commented out, and run: `docker build -t chatspan-ai . && docker run --rm -p 24287:24287 --env-file .env -v "$PWD/data:/app/data" chatspan-ai`
</details>
<details>
<summary><b>Call from an AI agent (REST / SSE)</b></summary>

Refresh models first, then create a session (posting `{}` uses your configured default chat, summary, and embedding models):
```bash
curl -s -X POST http://127.0.0.1:24287/api/models/refresh
curl -s -X POST http://127.0.0.1:24287/api/sessions -H "content-type: application/json" -d '{}'
curl -s -X POST http://127.0.0.1:24287/api/sessions/<session_id>/chat -H "content-type: application/json" -d '{"content":"Hello!","stream":true}'
```
With `"stream": true`, `/chat` returns `SSE` (`Server-Sent Events`). Pass `Authorization: Bearer <APP_ACCESS_TOKEN>` when auth is enabled, browse `/docs`, and see [docs/api.md](docs/api.md).
</details>

## Configuration

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `OPENAI_API_KEY` | string | `""` | Your own API key for the default chat provider (ChatSpan AI ships no key) |
| `OPENAI_BASE_URL` | string | `https://api.openai.com/v1` | Any OpenAI-compatible base URL |
| `DATA_DIR` | path | `./data` | SQLite database, session logs, and attachments |
| `APP_ACCESS_TOKEN` | string | `""` | Bearer token required for every API request when set |
| `COMPACTION_THRESHOLD` | float | `0.9` | Fraction of the context window that triggers compaction |
| `SAFE_DEFAULT_CONTEXT_LIMIT` | int | `32768` | Context limit assumed when the provider omits one |

Use the in-app **Settings** dialog to change options at runtime without restarting. See [.env.example](.env.example) and [docs/configuration.md](docs/configuration.md) for the full settings reference, runtime overrides, and debug logs.

> [!TIP]
> Testing a small local model? Override its context window under **More → Set context limit** so the context meter starts compaction at the right point.

## How it works

```mermaid
flowchart LR
    U["User message"] --> R{"Context meter"}
    R -->|"< 90% (default)"| M["Auto-recall + send"]
    R -->|">= 90%"| C["Compact older turns + keep recent"]
    C --> M
    M <-->|"On-demand recall"| L["Vector & log search"]
    C -->|"writes"| S[("Saved original messages and chat log")]
    S -->|"read by recall"| M
    S -->|"read by lookup tools"| L
```

## Security

Set `APP_ACCESS_TOKEN` before exposing the server beyond `127.0.0.1`; stored keys and secrets are restricted to the current OS user where supported. See [SECURITY.md](SECURITY.md) to report vulnerabilities privately.

The installed app asks whether to share usage statistics. If you say yes, it sends a short record of each app start, chat, message, reply and search or feedback use, with the app version, operating system and the hour, and no ID, so records can't be linked to you. It never sends chat transcripts or message content. If you say no, it sends nothing. You can change this in **Settings → Logging → Share usage statistics**.

## Status

**Beta.** The web UI, CLI (`chatspan`), and desktop (`chatspan-desktop`) work locally today. Planned next: PyPI release and multi-worker support (currently single-process).

## Development

```bash
git config core.hooksPath .githooks && uv sync --extra dev && uv lock --check
uv run ruff check . && uv run ruff format --check . && uv run mypy --strict src && uv run lint-imports
uv run python scripts/check_adapter_sync.py && uv run python scripts/generate_repo_map.py --check && uv run pytest -q && node --test "tests/ui/*.test.mjs"
```

Requires `Node.js 20+` for JS and Playwright browser checks ([scripts/ui-walkthrough/](scripts/ui-walkthrough/)). Enforces one-way layers (`api → services → tools → providers → storage → core`); see [docs/ai/architecture.md](docs/ai/architecture.md), [specs/](specs/), [CONTRIBUTING.md](CONTRIBUTING.md), and [CLA.md](CLA.md). External contributions are accepted only by maintainer invitation under [CLA.md](CLA.md), as [PolyForm Strict 1.0.0](LICENSE) does not permit unauthorized modifications.

## License

[PolyForm Strict 1.0.0](LICENSE) (source-available: noncommercial unmodified use only; no modifications, redistribution, or commercial use). Copyright © 2026 shifulegend. The licence covers ChatSpan AI's own code; third-party dependencies listed in [uv.lock](uv.lock) keep their respective licenses, and the GNU LGPL libraries among them can be replaced with your own versions (see [LICENSE](LICENSE)). Every installer carries `LICENSE.txt` and `THIRD-PARTY-NOTICES.txt` (each bundled package with its licence), written during the build; the Windows installer shows the licence before installing.
