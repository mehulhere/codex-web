# Codex Web high-level design

Implementation baseline `c44e242`. Check later changes to the linked source when working on a newer revision.

Codex Web, presented as Codex Mobile, is a self-hosted PWA for reading and
continuing Codex chats from a browser. Commands, tools, and file changes run on
the Linux host with the Codex installation's account and permissions. Model
inference uses the provider configured in Codex. Remote access depends on the
host remaining awake and reachable. [Project overview](../README.md)

## System boundaries

```mermaid
flowchart LR
    Browser["Browser or installed PWA"]
    Access["Private HTTPS via Tailscale Serve"]
    Provider["Configured model provider"]

    subgraph Host["Linux host"]
        Gateway["Node.js HTTP and SSE server"]
        CLI["codex app-server child process"]
        Desktop["Codex Desktop"]
        State[("Codex state and local workspace")]
        PwaState[("PWA sessions and uploads")]

        Gateway -->|JSON-RPC over stdio| CLI
        Gateway -->|Local IPC in Desktop mode| Desktop
        Gateway -->|Desktop state reads in Desktop mode| State
        Gateway --> PwaState
        CLI --> State
        Desktop --> State
    end

    Browser --> Access --> Gateway
    CLI --> Provider
    Desktop --> Provider
```

| Layer | Responsibility | Source |
| --- | --- | --- |
| `@farfield/web` | React chat UI, browser state, HTTP client, EventSource, and PWA registration | [Browser entry point](../apps/web/src/main.tsx), [API client](../apps/web/src/lib/api.ts) |
| `@farfield/server` | Static assets in production, HTTP routes, authentication, event fan-out, and transport selection | [Server entry point](../apps/server/src/index.ts), [Authentication](../apps/server/src/auth.ts) |
| `@farfield/api` | Typed adapters for app-server and Desktop IPC, Desktop actions, and thread stream reduction | [API package](../packages/codex-api/README.md) |
| `@farfield/protocol` | Shared Zod wire schemas and TypeScript types | [Protocol package](../packages/codex-protocol/README.md) |
| Codex host | Execution, persisted chats, model access, and the runtime's native queues | [Configuration](CONFIGURATION.md), [Local data](PRIVACY.md) |

Vite proxies `/api` and `/events` during development. In an installed deployment,
Node serves the built UI and the API from one origin. The same browser build
supports both runtime modes. [Vite configuration](../apps/web/vite.config.ts),
[Server service template](../systemd/codex-mobile.service)

## Runtime ownership

| Behavior | Desktop companion (default) | CLI-only |
| --- | --- | --- |
| Thread list and history | App-server, with Desktop sidebar metadata such as pins and project labels | App-server, with projects grouped by working directory |
| Composer sends | Existing chats use the Desktop delivery path when IPC is ready. New PWA threads start with app-server ownership. | App-server starts or resumes the thread and owns the turns the PWA starts. |
| Live conversation | Desktop stream snapshots and patches, combined with app-server history in the browser | App-server notifications trigger fresh reads through the same browser-facing interface. |
| Follow-ups | Desktop can handle active-chat follow-ups. The server also exposes the native app-server queue and may hold provisional follow-ups for app-server-owned threads. | The server holds provisional follow-ups during an active turn. Idle chats also support explicit native app-server queue admission. |
| Questions and approvals | Supported Desktop conversation actions use Desktop IPC. | Supported command and file approvals and user questions are brokered through app-server. |
| Desktop-specific controls | Supported Desktop settings and tools are available when the host provides them. | Desktop-specific routes are unavailable. Sent-message editing is disabled. |

Desktop ownership can move as a chat opens in Desktop or as app-server finishes
a PWA-owned turn. The server uses Desktop stream events and acknowledged
delivery to learn ownership. In CLI-only mode, Desktop connections and
discovery are skipped.
Concurrent control of a running CLI-only turn from a separate terminal process
is outside this design. [Ownership rules](../apps/server/src/thread-owner.ts),
[Mode configuration](CONFIGURATION.md#cli-only-mode)

## Live delivery and queue consistency

HTTP carries reads and mutations. Server-sent events (SSE) tell the browser
which view to refetch. The browser loads history and live state when a chat is
selected, refreshes the selected thread when events arrive, and polls live state
if the event stream drops. Reconnecting clients recover by reading current
snapshots. The browser merges current and persisted turns by identifier for
display. [Browser event handling](../apps/web/src/App.tsx),
[Conversation merge](../apps/web/src/lib/conversationState.ts)

One queue view combines admitted app-server rows, Desktop's queue where
applicable, and provisional rows held by the Node server. Edits, deletion, and
steering target the record's owning path. Browser reload rebuilds the view
from the server. Provisional rows survive a browser reload and are lost on
server restart. The native queue belongs to the Codex runtime that admitted
the entry. [Queue routing](LLD.md#follow-up-queues)

## Access and local data

- A non-loopback bind requires a configured password. When authentication is
  enabled, the session cookie gates the protected API and event stream. Remote
  debug access is disabled by default. The intended deployment uses private
  HTTPS on a trusted network. [Installation](INSTALL.md), [HTTP access](LLD.md#http-access-and-routes)
- The service worker caches the offline notice, manifest, and icon. Conversation
  reads, commands, and event delivery need the running host.
  [Service worker](../apps/web/public/service-worker.js)
- Codex manages its own chat and account state. The PWA stores session digests
  and uploaded images on the host. Debug traces and live browser test artifacts
  can contain sensitive data and belong on the host.
  [Data inventory](PRIVACY.md)
- Model requests go to the configured provider. The PWA password controls
  access to this service, while Codex controls model authentication, workspace
  permissions, and approval policy. [Project overview](../README.md)

## Lifecycle and readiness

The server can listen before the upstream connections are ready. Authenticated
health reports app-server and Desktop IPC readiness separately and identifies
the configured mode. Desktop IPC loss clears derived live state and schedules
a reconnect. Browser reads can recover after reconnect or a delayed upstream
start. [Server bootstrap](../apps/server/src/index.ts)

The installer creates a systemd user service and a periodic watchdog. The
watchdog tests the service and HTTP availability, checks authenticated chat
loading, and reports degraded chat reads separately. The installed startup
command adds a browser readiness gate for login, send, reload, resume, and
real queue operations in a dedicated test chat. Those checks consume Codex
usage. [Service watchdog](../scripts/codex-mobile-watchdog.sh),
[Testing and readiness](TESTING.md)

[Low-level design](LLD.md) · [Configuration](CONFIGURATION.md) ·
[Protocol maintenance](PROTOCOL-MAINTENANCE.md)
