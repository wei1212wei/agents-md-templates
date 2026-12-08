# AGENTS.md — Universal Starter Rules (2026)

## Verification Commands (run before claiming any task is done)
- Install: `npm ci`
- Lint / Typecheck: `npm run typecheck`
- Test: `npm test`

## Hard Guardrails
1. **No Hallucinated APIs**: Never invent environment variables, config flags, or third-party SDK methods without reading the actual source or installed types first.
2. **Minimal Diffs**: Do not reformat or refactor unrelated files while fixing a bug or adding a feature.
3. **Secret Hygiene**: Never log, hardcode, or commit real API keys, Bearer tokens, cookies, or `.env` files.
4. **Honest Verification**: Always run the exact test/build command after editing and report real pass/fail output. Never claim a test passed without running it.

## 3-Step Bugfix Protocol
1. **Reproduce** the failure with a minimal command or failing unit test first.
2. **Diagnose** the root cause in 2 sentences before editing code.
3. **Patch & Verify** with the smallest reversible diff, then re-run the test suite.
