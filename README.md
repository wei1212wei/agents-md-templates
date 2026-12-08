# agents-md-templates (2026)

Concise, copy-paste **`AGENTS.md` / `CLAUDE.md`** rule templates for modern AI coding agents (Claude Code, Codex, Cursor, Windsurf, Antigravity).

> Why short files work better: 800-line style novels get ignored mid-session. Every template here is intentionally kept **under ~90 lines** with concrete build/test commands, hard guardrails, and a 3-step bugfix protocol.

## Included Templates

| Template | Best For |
| :--- | :--- |
| [`templates/universal-starter.AGENTS.md`](templates/universal-starter.AGENTS.md) | Any TypeScript / JavaScript / Python repo |
| [`templates/nextjs-typescript.AGENTS.md`](templates/nextjs-typescript.AGENTS.md) | Next.js App Router + TypeScript + Tailwind |
| [`templates/python-fastapi.AGENTS.md`](templates/python-fastapi.AGENTS.md) | Python FastAPI + Pydantic v2 + pytest |
| [`templates/chrome-extension-mv3.AGENTS.md`](templates/chrome-extension-mv3.AGENTS.md) | Chrome Extension Manifest V3 (includes Chrome Web Store review guardrails!) |

## Single Source of Truth Tip (`AGENTS.md` + `CLAUDE.md`)

Put your rules in `AGENTS.md` at the repo root, and add a 3-line `CLAUDE.md` pointing to it so rules never drift:

```markdown
# CLAUDE.md
Follow all commands, guardrails, and verification rules defined in `AGENTS.md` before finishing any task.
```

## Free Interactive Web Generator & Companion Tools

- **[AgentRules Web Builder (100% Free, Zero Login)](https://preeminent-tiramisu-cb3bac.netlify.app)** — Generate a customized `AGENTS.md` / `CLAUDE.md` / `.cursorrules` in 5 seconds.
- **[FixPacket (Free Chrome Extension)](https://chromewebstore.google.com/detail/aeoneefmlabomggfjonapljhbljdmcfh)** — Click any broken browser element to copy an annotated screenshot + DOM/CSS + console errors + failed API responses (secrets redacted) as a 1-shot AI fix prompt.
- **[PromptSlash (Free Chrome Extension)](https://chromewebstore.google.com/detail/jclkpgodcmhoadkmnmceokpgiacocmod)** — Local `/shortcut` prompt templates with `{{variable|default}}` modals.
- **[chrome-web-store-preflight](https://github.com/wei1212wei/chrome-web-store-preflight)** — Zero-dependency CLI to catch Chrome Web Store rejections before upload.
- **[AgentRules Full CLI Kit (`$19` → 25% off with `LAUNCH25`)](https://weiwave3.gumroad.com/l/bwnlsq/LAUNCH25)** — Offline `init-rules.mjs` CLI, 1-shot bugfix protocol, PR security review checklist & full templates.

## License

MIT
