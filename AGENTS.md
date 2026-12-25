# Agent guidance

Use only Astra 6.3 (`gpt-6.3-astra`) for every delegated task, including routine checks, builds and tests. If Astra 6.3 is unavailable, keep the work in the main agent. Do not substitute another model.

Codex Web is the public source for the Codex Mobile PWA, derived from Farfield.
Read README.md and CONTRIBUTING.md before changes.

- Keep protocol boundaries validated with Zod and report mismatches explicitly.
- Inspect source before editing and preserve unrelated work.
- Use synthetic fixtures, reserved example domains, and generic paths.
- Never commit local configuration, credentials, chats, projects, raw traces,
  browser reports, or screenshots of real users.
- Run focused tests and type checks; exercise UI changes in a browser.
- Run pnpm check:public and inspect the diff before a public push.
- Live startup verification uses start-codex-pwa, including real send/resume and
  queue checks in its registered isolated chat. Never substitute a working chat.
- Preserve upstream license notices. Do not publish private Git history.

## Working across Desktop and CLI-only mode

- Use the [system design](docs/HLD.md) and [implementation guide](docs/LLD.md) to locate the owning layer. Confirm behavior on this branch before editing.
- For protocol or queue changes, trace the browser action through HTTP, the host adapter, event updates and reload. Check who owns the turn and which acknowledgements are durable. Cover disconnects and duplicate events.
- Split independent synthetic tests by mode. Keep one owner for shared schemas and check both consumers after integration. Never let concurrent agents share a live test chat or restart a running service without coordination.
- Separate offline evidence from live readiness. Editing these contributor instructions does not change the runtime model, provider, user configuration or account routing.
