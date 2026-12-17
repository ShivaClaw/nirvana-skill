# Project Nirvana — Context Stripper Skill (`nirvana-skill`)

**Privacy-preserving context stripper for OpenClaw agents with an existing local LLM.**

`nirvana-skill` is the lightweight companion to [`nirvana-plugin`](https://github.com/ShivaClaw/nirvana-plugin) for teams and operators who already run their own local inference engine (Ollama, vLLM, Llamafile, LM Studio, LocalAI, etc.). It routes requests locally first and strips private agent/user context before any fallback call reaches a cloud API.

---

## What It Does

- **Local-first routing:** answers on your own local LLM endpoint whenever possible.
- **Boundary stripping before cloud fallback:** removes `SOUL.md` (agent identity), `USER.md` (personal data), `MEMORY.md` (long-term memory), and session chat history before escalating a sanitized query to a cloud model.
- **Audit trail:** logs every local-vs-cloud boundary crossing so you can inspect what was stripped and what left the machine.

```
Request ─▶ Local LLM (Ollama / vLLM / LM Studio / etc.)
              ├─ Resolved locally ──▶ Return answer ($0, zero cloud exposure)
              └─ Cloud fallback   ──▶ Strip SOUL / USER / MEMORY / history
                                        ─▶ Send sanitized query only
                                        ─▶ Log audit entry & return answer
```

---

## Quick Start

**Prerequisites:** OpenClaw `2026.3.24+` and a reachable local LLM endpoint.

```bash
# Install from ClawHub
clawhub install shivaclaw/nirvana-local

# Point to your local LLM endpoint
openclaw nirvana-local configure \
  --local-endpoint http://localhost:11434 \
  --local-model qwen2.5:7b

# Verify status
openclaw nirvana-local status
```

Full configuration reference, supported local backends, and audit-log commands live in [`SKILL.md`](./SKILL.md).

---

## Related

- **[`nirvana-plugin`](https://github.com/ShivaClaw/nirvana-plugin)** — Full local-first OpenClaw plugin with bundled/automated local inference setup.
- **[`trishula-plugin`](https://github.com/ShivaClaw/trishula-plugin)** — Dialectic cognitive-cycle architecture for sovereign AI agents.
- **ClawHub listing:** [clawhub.ai/shivaclaw/project-nirvana-skill](https://clawhub.ai/shivaclaw/project-nirvana-skill)
- **Built by:** [Applied Autonomy LLC](https://appliedautonomy.xyz)

## License

[MIT](./LICENSE)
