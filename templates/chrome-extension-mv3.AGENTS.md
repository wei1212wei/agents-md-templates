# AGENTS.md — Chrome Extension (Manifest V3) Rules

## Verification Commands
- Unit tests: `npm test`
- Store preflight check: `node bin/cws-preflight.mjs ./extension`

## Manifest V3 & Chrome Web Store Guardrails
1. **Minimal Permissions**: Prefer `activeTab` and `storage` over `<all_urls>` or `*://*/*`. Justify every permission in the Privacy tab.
2. **No Remote Code**: Never load remote scripts, `eval()`, or inline event handlers (`onclick="..."`) — MV3 CSP strictly blocks them.
3. **Hard Store Limits**: Keep `manifest.json` `description` <= 132 chars and `name` <= 75 chars.
4. **Yellow Argon Prevention**: Never list 3+ third-party brand names or `Tags:` blocks in Chrome Web Store descriptions (triggers ~15-minute keyword-spam auto-rejection).
5. **Screenshot Specs**: Export store screenshots at exact `1280x800` or `640x400` RGB PNG/JPEG with **no alpha channel**.
6. **Zero-Backend Privacy**: Keep user data in `chrome.storage.local`. Never exfiltrate DOM content, tokens, or screenshots to third-party servers.
