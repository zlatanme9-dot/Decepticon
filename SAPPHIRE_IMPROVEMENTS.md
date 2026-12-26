# Sapphire Fork Improvements - Decepticon

Forked for personal local-first, privacy-focused red team research and integration with Sapphire's stack (handoff agent, REA agents, local uncensored models on MSI Windows).

## Goals
- Fully local operation: prefer Ollama / local GGUF (DeepSeek-V4-Pro, Heretic/Unsloth Qwen) over cloud APIs.
- Strict closed-loop: no telemetry, no external echo, no cloud fallback unless explicitly enabled.
- Windows MSI native support improvements (PowerShell, Docker Desktop, GPU where possible).
- Integration with personal REA / Ghidra workflows and handoff sandboxed agents.
- Privacy hardening: metadata stripping, isolated networks, no unnecessary logging.

## Next steps
1. Review Docker Compose for local-only defaults.
2. Add model profiles for local Ollama.
3. Document MSI setup (CUDA if available, Termux/Android cross notes).
4. MCP enhancements for Claude Code + local agents.

**Authorized use only.** This is for research and authorized engagements.

Created 2026-12-26.
