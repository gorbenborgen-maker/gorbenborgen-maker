Building local-first, zero-telemetry developer tools for LLM agents, MCP, and local inference pipelines.

### Active Projects

| Project | Version | Description |
| --- | --- | --- |
| **[CallBrace](https://github.com/gorbenborgen-maker/callbrace)** | `v2.4.8` | Local-first tool-calling reliability proxy for Ollama, llama.cpp, vLLM, and MCP. Repairs malformed JSON/tool arguments, enforces JSON Schema contracts, and adds deterministic policy gates with zero cloud dependency. (`Apache-2.0`, [PyPI](https://pypi.org/project/callbrace/)) |
| **[converse-local](https://github.com/gorbenborgen-maker/converse-local)** | `v0.3.5` | Local AWS Bedrock Converse API emulator for Ollama (`Converse`, `ConverseStream`, `ApplyGuardrail`, `CountTokens`) with OpenAI bridge, VCR cassettes, and mid-stream fault injection. (`Apache-2.0`, PyPI + GHCR) |
| **[prefixprobe](https://github.com/gorbenborgen-maker/prefixprobe)** | `v0.2.1` | 8-provider KV/prompt-cache drift auditor for detecting cache invalidation, prefix divergence, and unexpected token billing across LLM providers. (PyPI + GHCR) |
| **[SECTOR ZERO](https://github.com/gorbenborgen-maker/sector-zero)** | — | Local 2.5D multi-agent survival simulation running autonomous Ollama agents over SQLite WAL, testing motivated rumor drift and information fidelity under resource scarcity. (`MIT`) |

### Focus Areas

- Local-first LLM tooling & testing infrastructure (prompt caching, tool calling, Bedrock & OpenAI wire protocols)
- Local-to-cloud LLM agent reliability (structured output, deterministic CI, fault injection)
- Zero-bloat CLI and proxy tooling (Python, SQLite, zero telemetry)
