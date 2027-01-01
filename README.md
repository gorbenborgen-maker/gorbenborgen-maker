# Local-First AI Agent & LLM Engineering Stack

Built and maintained by **[gorbenborgen-maker](https://github.com/gorbenborgen-maker)** · All tools are **Apache-2.0**, offline-first, and zero-telemetry.

```mermaid
flowchart TD
  App["Agent / boto3 Client"] --> PP["prefixprobe :8790 — Prompt & KV-Cache Audit"]
  PP --> CL["converse-local :8788 — Bedrock Converse + VCR + Guardrails"]
  CL --> CB["CallBrace :8787 — Tool-Call Repair & Policy Firewall"]
  CB --> OL["Ollama :11434 / llama.cpp :8080 / vLLM :8000"]
  OL -. "VRAM / KV-Cache / Logs" .-> HUD["ctxhud — Live Terminal HUD & Flamegraph"]
```

## Released Projects (PyPI + GHCR)

| Project | Role | Latest | Install |
| :--- | :--- | :---: | :--- |
| **[CallBrace](https://github.com/gorbenborgen-maker/callbrace)** | OpenAI/Anthropic/Responses repair proxy, MCP schema diet, loop guard & policy firewall | `v2.4.8` | `pip install callbrace` |
| **[converse-local](https://github.com/gorbenborgen-maker/converse-local)** | Local AWS Bedrock Converse / ConverseStream emulator, guardrails & VCR cassettes | `v0.3.6` | `pip install converse-local` |
| **[prefixprobe](https://github.com/gorbenborgen-maker/prefixprobe)** | Runtime & CI prompt/KV-cache drift auditor (`SARIF`, `JUnit`, `Markdown`, JSONL & VCR) | `v0.2.2` | `pip install prefixprobe` |
| **[ctxhud](https://github.com/gorbenborgen-maker/ctxhud)** | Live terminal HUD for Claude Code, Codex, Gemini CLI, OpenCode, Cursor & local LLMs | `v0.1.1` | `pip install ctxhud` |

## Run the Full Stack Together

All four packages share one clean Python 3.10–3.13 environment with zero dependency conflicts:

```bash
pip install callbrace converse-local prefixprobe ctxhud
```

Standard non-conflicting local ports:

- `11434` — Ollama (`llama3.2:3b`, `qwen3:8b`, `deepseek-r1:8b`, etc.)
- `8787` — `callbrace serve --upstream http://127.0.0.1:11434 --port 8787`
- `8788` — `converse-local serve --upstream http://127.0.0.1:8787/v1 --port 8788 --cassette-dir cassettes --cassette-mode record`
- `8790` — `prefixprobe proxy --upstream http://127.0.0.1:8788 --port 8790 --provider bedrock --trace trace.jsonl`
- Live HUD — `ctxhud` (monitors active coding-agent sessions + loopback Ollama VRAM/KV-cache)

## Roadmap

- **`evalstat`** *(in progress)* — statistical CI gate for LLM & agent regressions (Wilson CI, McNemar exact test, paired bootstrap, SPRT) over JSONL & `converse-local` cassettes.
- **`mcpsbx`** *(planned)* — lightweight filesystem/network/env sandbox runner for local MCP servers.
