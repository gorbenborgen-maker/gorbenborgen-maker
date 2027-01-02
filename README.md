# Local-First AI Agent & LLM Engineering Stack

Built and maintained by **[gorbenborgen-maker](https://github.com/gorbenborgen-maker)** · All 7 tools are **Apache-2.0**, **offline-first**, **zero-telemetry**, and verified together in a single Python 3.10–3.13 environment with **zero dependency conflicts**.

<p align="center">
  <img src="./stack-architecture.svg" alt="Local-First AI Agent Stack Architecture — 7 Composable Tools" width="100%">
</p>

## Why Connect Them Together?

Each tool works standalone in under 30 seconds — and snaps cleanly into the rest of the stack with **non-conflicting default ports (`8787` / `8788` / `8790`)** and shared formats (**JSONL traces**, **VCR cassettes**, **SARIF**, **JUnit**, **HTML**):

- **Zero-cost local Bedrock & OpenAI agent dev**: Chain `prefixbrace :8790` → `converse-local :8788` → `callbrace :8787` → `Ollama / llama.cpp / vLLM :11434`. You get prompt/KV-cache drift auditing, AWS Bedrock Converse + Guardrails + VCR recording, and malformed tool-call JSON repair + loop killing on every single request.
- **Defense-in-depth for autonomous agents**: `CallBrace` guards the **LLM boundary** (repairs broken tool calls, shrinks bloated MCP schemas, blocks loops), while `mcpbrace` sandboxes the **MCP tool server boundary** (tool allowlists, env secret scrubbing, schema lockfiles, OS isolation, `audit.jsonl`).
- **Live context & VRAM visibility**: Run `ctxhud` alongside your agents to watch real-time context saturation, KV-cache shifts, and local GPU VRAM across Claude Code, Codex, Gemini CLI, Cursor, and Ollama — then hand off cache-shift alerts directly to `prefixbrace` to pinpoint the exact byte that busted the cache.
- **Air-gapped CI/CD quality gates**: Replay `converse-local` VCR cassettes and traces offline in GitHub Actions, gate quantization upgrades (`Q4` vs `Q8`/`FP16`) with `quantbrace`, and catch statistically significant eval regressions with `sigdiff` (Wilson CI, McNemar, paired bootstrap, SPRT) — all exporting native GitHub **SARIF** & **JUnit**.

## Released Stack (All 7 on PyPI + GHCR)

| Layer | Project | What It Solves | Latest | Default Port / Mode | Install |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Runtime Proxy** | **[CallBrace](https://github.com/gorbenborgen-maker/callbrace)** | OpenAI/Anthropic/Responses tool-call repair proxy, MCP schema diet, loop guard & policy firewall | `v2.4.8` | `:8787` | `pip install callbrace` |
| **Runtime Proxy** | **[converse-local](https://github.com/gorbenborgen-maker/converse-local)** | Local AWS Bedrock Converse / ConverseStream emulator, guardrails & deterministic VCR cassettes | `v0.3.8` | `:8788` | `pip install converse-local` |
| **Cache & CI Audit** | **[prefixbrace](https://github.com/gorbenborgen-maker/prefixbrace)** | Runtime & CI prompt/KV-cache drift auditor (`PP001`–`PP012`, `SARIF`, `JUnit`, JSONL & VCR) | `v0.3.0` | `:8790` / CLI | `pip install prefixbrace` |
| **Observability** | **[ctxhud](https://github.com/gorbenborgen-maker/ctxhud)** | Live terminal HUD, cache doctor, MCP bloat auditor & HTML/SVG flamegraph for coding agents & local LLMs | `v0.1.1` | TUI / CLI | `pip install ctxhud` |
| **MCP Security** | **[mcpbrace](https://github.com/gorbenborgen-maker/mcpbrace)** | Zero-dependency sandbox, schema lockfile & least-privilege policy firewall for local MCP servers | `v1.0.2` | stdio / CLI | `pip install mcpbrace` |
| **Quantization Gate** | **[quantbrace](https://github.com/gorbenborgen-maker/quantbrace)** | Zero-dependency GGUF inspector & quantization-drift regression gate (JSON/tool-call drift, KL/logprobs, 6 report formats) | `v1.0.0` | CLI / CI | `pip install quantbrace` |
| **Eval CI Gate** | **[sigdiff](https://github.com/gorbenborgen-maker/sigdiff)** | Zero-dependency statistical CI regression gate (Wilson CI, McNemar, paired bootstrap, SPRT) over JSONL & VCR cassettes | `v1.0.0` | CLI / CI | `pip install sigdiff` |

### One-Command Runtime Stack (Docker Compose)

Spin up the full local proxy chain (`prefixbrace :8790` → `callbrace :8787` → host Ollama `:11434`, plus AWS Bedrock `converse-local :8788`) using [`docker-compose.yml`](./docker-compose.yml):

```bash
docker compose up -d
# Optional terminal HUD demo:
docker compose --profile hud run --rm ctxhud --demo
```

## Install & Run the Entire Stack Together

All 7 packages install cleanly into one virtual environment (`pip check` verified clean on Python 3.10–3.13, Linux & Windows):

```bash
pip install callbrace converse-local prefixbrace ctxhud sigdiff mcpbrace quantbrace
```

### 1. Local Runtime Proxy Chain (Zero Port Collisions)

```bash
# Terminal 1 — Tool-call repair & policy firewall in front of Ollama (:11434)
callbrace serve --upstream http://127.0.0.1:11434 --port 8787

# Terminal 2 — AWS Bedrock Converse emulator + VCR recorder -> CallBrace (:8787)
converse-local serve --upstream http://127.0.0.1:8787/v1 --port 8788 --cassette-dir cassettes --cassette-mode record

# Terminal 3 — Prompt & KV-cache drift proxy -> converse-local (:8788)
prefixbrace proxy --upstream http://127.0.0.1:8788 --port 8790 --provider bedrock --trace trace.jsonl

# Terminal 4 — Live terminal HUD for coding agents & local GPU VRAM
ctxhud
```

### 2. Sandbox Your MCP Servers

```bash
mcpbrace run --config mcpbrace.toml -- npx -y @modelcontextprotocol/server-filesystem ./workspace
```

### 3. Run Offline CI/CD Regression Gates

```bash
# Audit KV-cache drift on recorded traces / converse-local VCR cassettes
prefixbrace audit trace.jsonl --format sarif -o prefixbrace.sarif

# Gate local GGUF quantization upgrades (Q8 vs Q4) on tool-call & JSON fidelity
quantbrace diff --baseline q8_runs.jsonl --candidate q4_runs.jsonl --format sarif -o quantbrace.sarif

# Gate agent eval pass-rate regressions with statistical rigor
sigdiff compare baseline_eval.jsonl candidate_eval.jsonl --format sarif -o sigdiff.sarif
```

---

All projects are open source under **Apache License 2.0**, built and maintained by **[gorbenborgen-maker](https://github.com/gorbenborgen-maker)**.
