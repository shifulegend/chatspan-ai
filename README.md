# ChatSpan AI

**Long chats that never forget.** ChatSpan AI is a chat app for any OpenAI-compatible model that runs on your own computer. When a chat gets long, it sums up the older part and keeps every original word, so it can still find the detail you mentioned an hour ago.

License: PolyForm Strict 1.0.0. Beta. Windows and Linux.

<p align="center">
  <video src="assets/chatspan-ai-launch.mp4" poster="assets/chatspan-ai-launch-poster.jpg" controls muted playsinline width="720">
    <a href="assets/chatspan-ai-launch.mp4"><img src="assets/chatspan-ai-launch-poster.jpg" alt="Poster of the ChatSpan AI launch video: a long chat reaches its context limit, older turns are summed up, and a question about the first message still gets the right answer." width="720"></a>
  </video>
</p>

<p align="center"><sub>A 20-second look: the context meter warns that compaction will run, older turns are summed up and kept, and a question about the very first message is still answered. <a href="assets/chatspan-ai-launch.mp4">Watch the video (MP4, 1 MB)</a>.</sub></p>

## Screenshots and Linux demo

Real screenshots from the Linux app connected to a local Ollama model
(qwen2.5:1.5b for chat, nomic-embed-text for search by meaning). No API key
was used, and usage statistics were set to No.

![Linux install and checksum check](assets/screenshots/01-linux-install-and-checksum.png)

![Connect a model](assets/screenshots/02-connect-a-model.png)

![Pick Ollama models](assets/screenshots/03-pick-ollama-models.png)

![Consent yes](assets/screenshots/04-consent-yes.png)

![Compact now menu](assets/screenshots/05-compact-now-menu.png)

![Recall after compaction](assets/screenshots/06-recall-after-compaction.png)

Watch the full Linux install, Ollama connection, and first chat:
[chatspan-ai-linux-ollama-demo.mp4](assets/chatspan-ai-linux-ollama-demo.mp4)
(2 minutes 39 seconds, 2 MB)

Checksums for the demo video and screenshots are in
[assets/SHA256SUMS-demo.txt](assets/SHA256SUMS-demo.txt). Release downloads
keep their own checksums in `SHA256SUMS.txt` on each release.

## Why

Long AI chats hit token limits, blur details, or force restarts. ChatSpan AI keeps one continuous thread going:

| Where chats break | How ChatSpan AI fixes it |
| --- | --- |
| Threads hit the limit and refuse the next turn | **Sums up** older turns into a short summary with topic notes before the chat runs out of room, and keeps every original turn saved |
| Summaries blur character names, rules, or numbers | **Recall** finds related earlier turns before each reply, and the model can search the full chat log when it needs more |
| Overflow errors catch you off guard mid-session | **Live context meter** measures every message and warns before compaction |

One app for Windows and Linux that runs on your own computer. Your chats are saved there, with nothing else to set up.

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
- **Web UI + API:** A keyboard-accessible web app and a streaming HTTP API (REST + Server-Sent Events).

## Install (beta)

Download from the [latest release](https://github.com/shifulegend/chatspan-ai/releases/latest):

- **Windows:** run `ChatSpan-AI-Setup.exe`. It installs to `C:\Program Files\ChatSpan AI` and adds Start menu and desktop shortcuts. The installer also offers "only for me" (no admin rights).
- **Debian, Ubuntu and derivatives:** `sudo apt install ./chatspan-ai_amd64.deb`, then start **ChatSpan AI** from your app menu or run `chatspan-ai`. It installs to `/opt/chatspan-ai`.
- **Other Linux (x86_64), no root:** `curl -fsSL https://github.com/shifulegend/chatspan-ai/releases/latest/download/install-linux.sh | sh` installs under `~/.local/share/chatspan-ai`.

Each release lists SHA-256 checksums in `SHA256SUMS.txt`. Versions for Mac and Android are not available yet.

Your chats and settings live in your user data folder (`%LOCALAPPDATA%\ChatSpanAI` on Windows, `~/.local/share/chatspan-ai` on Linux), never in the install folder, so upgrading or uninstalling does not touch them. A new install starts with an empty database.

## First start

Open ChatSpan AI and add a provider under **More → Provider → Add provider…** (OpenAI, OpenRouter, Gemini, Ollama, llama.cpp or any OpenAI-compatible address). Change other options in the **Settings** dialog; no files need editing.

> [!TIP]
> Testing a small local model? Override its context window under **More → Set context limit** so the context meter starts compaction at the right point.

## API

The installed app also serves a local REST API at `http://127.0.0.1:24287`, with streaming over Server-Sent Events:

```bash
curl -s -X POST http://127.0.0.1:24287/api/models/refresh
curl -s -X POST http://127.0.0.1:24287/api/sessions -H "content-type: application/json" -d '{}'
curl -s -X POST http://127.0.0.1:24287/api/sessions/<session_id>/chat -H "content-type: application/json" -d '{"content":"Hello!","stream":true}'
```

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

## Privacy

The installed app asks whether to share usage statistics. If you say yes, it sends records under a random install ID: app starts and activity, setup type, country, the optional answer to where you heard of the app, provider and model family, message and reply statistics, feature use and crash locations. The full list is at [chatspanai.com/privacy.html](https://www.chatspanai.com/privacy.html). It never sends chat transcripts or message content. If you say no, it sends nothing and the ID is deleted. You can change this in **Settings → Logging → Share usage statistics**.

## Problems

To report a bug or a problem, open an issue in this repository.

## Status

**Beta.** Windows and Linux only for now.

## License

[PolyForm Strict 1.0.0](https://polyformproject.org/licenses/strict/1.0.0) (source-available: noncommercial unmodified use only; no modifications, redistribution, or commercial use). Copyright © 2026 shifulegend. Every installer includes `LICENSE.txt` and `THIRD-PARTY-NOTICES.txt` (each bundled package with its licence); the Windows installer shows the licence before installing.
![Consent yes](assets/screenshots/04-consent-yes.png)

![Compact now menu](assets/screenshots/05-compact-now-menu.png)

