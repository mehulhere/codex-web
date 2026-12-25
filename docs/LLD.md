# Codex Web low-level design

Implementation baseline `c44e242`. Check later changes to the linked source when working on a newer revision.

This document follows a request from the PWA through the Node server to Codex
and back. See the [high-level design](HLD.md) for the deployment and ownership
model.

## HTTP access and routes

`apps/web/src/main.tsx` mounts the app and registers the service worker. The
browser asks `/api/auth/session` whether a password is required and calls
`/api/auth/login` if needed. When configured, the server authenticates protected
`/api/*` routes and `/events` before handling them. The session, login, and logout
endpoints remain accessible for establishing and clearing sessions.
[Web entry point](../apps/web/src/main.tsx), [HTTP router](../apps/server/src/index.ts)

`AuthService` rate limits failed logins and issues an HTTP-only,
`SameSite=Strict` cookie. HTTPS deployments can set the `Secure` flag.
A successful protected request can renew the sliding expiry. The state file
stores session digests and expiry timestamps. The remote debug gate uses
request network classification and the explicit remote-debug setting.
[Authentication](../apps/server/src/auth.ts), [Network classification](../apps/server/src/network.ts)

In the table, `{threadId}`, `{messageId}`, and `{requestId}` are placeholders.

| HTTP route | Role |
| --- | --- |
| `GET /api/health` | Returns `appReady`, `ipcConnected`, `ipcInitialized`, and `cliOnly` among the server flags. The UI uses the mode to select readiness checks and controls. |
| `GET /events` | Opens an SSE subscription and immediately receives a runtime state snapshot. |
| `GET /api/threads`, `POST /api/threads` | Lists chats and starts a thread. A new thread's settings are retained until its first send. |
| `GET /api/threads/{threadId}` | Reads app-server metadata and, when requested and available, turns. |
| `GET /api/threads/{threadId}/live-state` | Reads Desktop live state or a CLI thread snapshot. Includes queue data and, in CLI-only mode, pending CLI requests. |
| `POST /api/threads/{threadId}/messages` | Accepts text and optional image upload IDs. The current owner and steering intent determine send, queue, or steer behavior. |
| `POST /api/threads/{threadId}/interrupt` | Requests interruption through the selected transport. |
| `GET /api/threads/{threadId}/queue` | Lists the merged queue. CLI-only `POST` explicitly admits an idle text follow-up. |
| `PATCH /api/threads/{threadId}/queue/{messageId}`, `DELETE /api/threads/{threadId}/queue/{messageId}` | Edits or removes the selected queue record. |
| `POST /api/threads/{threadId}/queue/{messageId}/steer` | Delivers a queued record immediately using its owning transport. |
| `POST /api/threads/{threadId}/cli-requests/{requestId}` | Submits an explicit decision or answers for a pending CLI request. |

Route handlers validate bodies with Zod. The JSON reader limits request bodies
to 1 MiB. Sensitive JSON responses normally use `no-store`, selected JSON reads
use private ETag revalidation, and chat media has its own private cache policy.
The service worker leaves the API and SSE paths to the network.
[HTTP schemas](../apps/server/src/http-schemas.ts), [HTTP security](../apps/server/src/http-security.ts),
[Conditional JSON](../apps/server/src/http-cache.ts), [Service worker](../apps/web/public/service-worker.js)

## Protocol adapters

| Boundary | Wire contract | Failure handling |
| --- | --- | --- |
| App-server | The Node process spawns `codex app-server`. JSON-RPC travels as newline-delimited JSON on stdio. The transport shares one initialization promise, correlates timed requests by numeric ID, and dispatches notifications and server requests separately. | Transport closure rejects pending calls and resets initialization. A later call can start a fresh child. Method-specific schemas in the API client validate supported payloads. |
| Desktop IPC | The socket uses a 4-byte little-endian payload length followed by UTF-8 JSON. The incremental decoder handles fragmented reads. The client validates envelopes, initializes its client identity, and correlates timed requests by ID. | Invalid framing or envelope data closes the socket and rejects pending requests. The Node server clears owner and live caches on disconnect and schedules reconnection. |
| Desktop thread stream | Typed `thread-stream-state-changed` broadcasts carry a snapshot or revisioned patch batch. | A patch applies to a cloned state at the expected base revision and the result is validated. A failed reduction preserves the last valid state and quarantines that thread until a fresh snapshot. |

Schema validation belongs at the receiving boundary. The shared package defines
wire types and parse helpers. The transport handles framing, envelope variants,
request correlation, and timeouts. The typed adapter handles method-specific
requests and results. Official CLI schema fingerprints track the app-server
surface. Desktop IPC compatibility still needs fixtures and a host check.
[App-server transport](../packages/codex-api/src/app-server-transport.ts),
[App-server adapter](../packages/codex-api/src/app-server-client.ts),
[Desktop client](../packages/codex-api/src/ipc-client.ts),
[IPC decoder](../packages/codex-api/src/ipc-frame-decoder.ts),
[Protocol maintenance](PROTOCOL-MAINTENANCE.md)

## Send and ownership

```mermaid
flowchart TD
    Send["POST thread messages"] --> Resolve["Validate text and session-scoped upload IDs"]
    Resolve --> Route{"CLI-only or app-server-owned thread"}
    Route -->|Yes| AppReady{"App-server ready"}
    Route -->|No| IpcReady{"Desktop IPC connected and initialized"}
    AppReady -->|No| Unavailable["Return unavailable"]
    IpcReady -->|No| Unavailable
    IpcReady -->|Yes| Desktop["Use Desktop submission path"]
    Desktop -->|Active with no steer intent| Append["Append a Desktop follow-up"]
    Desktop -->|Idle text| Composer["Type and submit using Desktop composer"]
    Desktop -->|Steering or idle images| Direct["Use owner-targeted Desktop input"]
    Desktop -->|Recognized request-unavailable failure| App["Use app-server submission path"]
    AppReady -->|Yes| App
    App -->|First send or idle thread| Start["Start turn with thread settings"]
    App -->|Active or already queued with no steer intent| Pending["Hold a provisional follow-up"]
    App -->|Steer requested| Steer["Resolve active turn ID and steer"]
```

1. Thread creation calls `thread/start` and records app-server ownership and the
   initial settings. The first send can use those settings without an extra resume.
   For an existing app-server thread, `thread/resume` supplies the metadata needed
   before `turn/start`. CLI-only history reads omit turns for newly created
   threads until the first message materializes them.
2. In Desktop mode, an existing chat enters the Desktop send path once IPC is
   connected and initialized. An acknowledged native submit or queue append
   tells the server which owner handled it. Owner-targeted direct input can
   discover the owner and load thread settings to build its turn template.
   Discovery coalesces concurrent lookups for the same thread.
3. Only recognized Desktop request-unavailable errors, including a missing
   handler or specific request timeouts, activate the app-server fallback.
   Missing IPC readiness returns an error before submission. A later Desktop
   stream event can transfer ownership back to Desktop. The app-server send
   path checks ownership before starting a turn or adding a follow-up.
4. HTTP success acknowledges turn submission or queue admission. The browser
   refreshes live state and the queue for progress. For app-server steering
   the adapter supplies the expected active turn ID, and interrupt uses the
   runtime's active turn ID.

[Composer delivery](../apps/server/src/composer-message-delivery.ts),
[Owner discovery](../apps/server/src/owner-discovery.ts),
[Thread ownership](../apps/server/src/thread-owner.ts),
[Desktop actions](../packages/codex-api/src/service.ts)

## Follow-up queues

| Record | Where it comes from | Lifecycle |
| --- | --- | --- |
| Admitted app-server submission | `thread/queue/list` reads the native queue and paginates the result. In CLI-only mode an explicit idle admission calls `thread/queue/add`. | Membership follows the native runtime. The server updates or deletes by the native queue ID. To deliver immediately, it steers an active turn and then deletes the row, or calls `thread/queue/start` when idle. |
| Desktop follow-up | Active Desktop submissions append through IPC. The server refreshes its Desktop view from IPC broadcasts and Desktop's persisted queue state. | Edits and deletes publish a replacement queue through Desktop IPC. Steering uses the Desktop owner and the queued message's context. |
| Provisional PWA follow-up | An app-server-owned thread already has an active turn or earlier provisional work. The item stays in the Node server's per-thread queue. | The browser can reload and see it again while the server is running. The item is lost when the Node service restarts. |

The merged response places the native rows in app-server order ahead of later
local rows. It suppresses a Desktop row whose ID matches a native
`clientUserMessageId` and combines the remaining records by ID and creation
time. Queue operations dispatch to the runtime or local queue that owns the
record.
[Queue aggregation and routing](../apps/server/src/index.ts),
[Desktop queue](../apps/server/src/desktop-follow-up-queue.ts)

The provisional queue serializes enqueue-or-send, flush, handoff, and idle
release per thread. A 750 ms timer sends the oldest ready row when the thread
is idle and still app-server-owned. The head remains queued if delivery
rejects. In Desktop mode, if Desktop takes ownership, the server can hand off
provisional rows through acknowledged Desktop appends. After
`turn/completed`, Desktop mode releases an app-server-owned thread with no
provisional queue via `thread/unsubscribe`.
[Provisional queue](../apps/server/src/app-server-follow-up-queue.ts),
[Server timers and ownership](../apps/server/src/index.ts)

An explicit CLI-only queue admission requires an idle thread with no
provisional follow-ups. Before calling `thread/queue/add` the server
unsubscribes the idle engine to defer consumption until a subsequent resume or
start. A synthetic request to the relative route `/api/threads/thread-demo/queue`
uses this body. The authenticated response contains the native queue
`messageId` to use for future actions.

```json
{"text": "Summarize the test results."}
```

## Events and browser reconciliation

```mermaid
sequenceDiagram
    participant PWA as Browser PWA
    participant API as Node server
    participant Source as Active runtime
    PWA->>API: Open GET /events
    API-->>PWA: Initial runtime state
    Source-->>API: Desktop stream or CLI notification
    API-->>PWA: thread-live-state-changed
    PWA->>API: GET thread live-state and queue
    opt CLI-only live snapshot or native queue read
        API->>Source: Read current state
        Source-->>API: Return snapshot or queue
    end
    API-->>PWA: Return current views
    Note over PWA,API: Reconnection uses fresh HTTP reads
```

The Node server keeps Desktop stream state by thread. The accumulator waits
for a snapshot before applying patches, then enforces revision matching and
validates the document after applying each batch.
Desktop live responses project the two most recent turns plus any in-progress
turns. CLI-only uses an app-server thread read instead and coalesces CLI
notifications by thread for 150 ms.
[Desktop reducer](../packages/codex-api/src/live-state.ts),
[Server event handling](../apps/server/src/index.ts)

The same EventSource handles named `thread-live-state-changed` events and
generic events such as `queued-follow-ups-changed`. A synthetic named
notification contains only its type and thread ID.

```text
event: thread-live-state-changed
data: {"type":"thread-live-state-changed","threadId":"thread-demo"}
```

The browser coalesces selected-thread live and queue reads, ignores stale
responses after selection changes, and polls live state every five seconds
while disconnected. It also refreshes the queue every three seconds while
the page is visible. When generation settles, the durable read catches up.
For display, durable turns retain their order and eligible live turns replace
matching IDs or append when absent.
[Browser refresh logic](../apps/web/src/App.tsx), [Refresh policy](../apps/web/src/thread-refresh.ts),
[Conversation merge](../apps/web/src/lib/conversationState.ts)

SSE is an invalidation channel. Recovery uses fresh HTTP reads after reconnect.
The server disconnects a subscriber before its buffered output would exceed
256 KiB. Diagnostic history and retained raw stream frames each have a
16 MiB budget and an entry limit. An SSE history notification is an
invalidation with a null entry. Debug detail is fetched separately.
[SSE writer](../apps/server/src/sse.ts), [Bounded buffers](../apps/server/src/byte-bounded-buffer.ts)

## CLI approvals and questions

The CLI request registry supports command approval, file-change approval, and
user questions. It keeps the app-server RPC ID server-side and exposes a
browser-facing request ID scoped to the thread. A reply must use an offered
one-time decision or provide answers keyed to the pending question IDs. Stale
or mismatched replies fail. Pending requests end when resolved, when their
turn completes, when transport closes, or after ten minutes. Unsupported
requests produce an RPC error. Decisions and pending requests stay in memory.
[CLI registry](../apps/server/src/cli-runtime.ts),
[Shared CLI schemas](../packages/codex-protocol/src/cli.ts),
[Browser request controls](../apps/web/src/components/CliRequests.tsx)

## Images and persistence

The composer uploads an image through the authenticated upload route and sends
its ID in the message payload. The server enforces supported content types,
a 20 MiB limit per upload, and up to eight distinct upload IDs per message.
The upload store resolves IDs against the session and hands local image paths
to the selected Codex transport. Successful immediate sends mark uploads
consumed, while queued records retain image references for delivery or removal.
The cleanup job removes expired ready uploads. Consumed files can remain
available to chat history.
[Upload handler](../apps/server/src/image-upload-http.ts),
[Upload store](../apps/server/src/image-upload-store.ts), [Chat image resolution](../apps/server/src/thread-media.ts)

Session digests and uploads are local files. The Desktop stream accumulator,
owner cache, provisional queue, pending CLI requests, and bounded diagnostics
are in memory. An explicitly opened trace can capture traffic on disk and must
stay private. For file locations and what is safe to share, see the
[data inventory](PRIVACY.md).

## Startup, shutdown, and verification

The server validates startup configuration, checks the built UI when static
serving is enabled, and binds HTTP before upstream bootstrap completes.
Bootstrap probes app-server and, in Desktop mode, connects and initializes
IPC. A signal begins HTTP drain, ends event streams, and bounds the wait for
stalled connections. It also clears timers and subscriptions, closes pending
CLI requests, and closes the transports.
[Server entry point](../apps/server/src/index.ts), [HTTP shutdown](../apps/server/src/http-shutdown.ts)

Use the smallest relevant synthetic suite when changing a boundary.

| Changed boundary | Verification |
| --- | --- |
| Framing or upstream schema | Run the [IPC decoder fixtures](../packages/codex-api/test/ipc-frame-decoder.test.ts), [app-server transport tests](../packages/codex-api/test/app-server-transport.test.ts), or [protocol fixtures](../packages/codex-protocol/test/sanitized-fixtures.test.ts). Compare CLI schemas with the [protocol maintenance workflow](PROTOCOL-MAINTENANCE.md). |
| Ownership or queueing | Run the [composer delivery](../apps/server/test/composer-message-delivery.test.ts), [provisional queue](../apps/server/test/app-server-follow-up-queue.test.ts), and [Desktop queue](../apps/server/test/desktop-follow-up-queue.test.ts) tests relevant to the change. |
| Events or reconciliation | Run the [SSE tests](../apps/server/test/sse.test.ts), [stream reducer tests](../packages/codex-api/test/live-state.test.ts), and [browser refresh tests](../apps/web/test/thread-refresh.test.ts). |
| CLI integration | Run `pnpm build` then `pnpm test:cli-only` with Chrome. The [synthetic integration](../scripts/cli-only.test.mjs) checks sends, approvals, reload, and queue actions, including that CLI-only makes zero connections to the fake Desktop socket. |
| Installed readiness | Follow the [live testing guide](TESTING.md#live-readiness-checks) for the dedicated isolated chat and both browser gates. Treat reports as private. |

For repository-wide validation, use the commands in
[Contributing](../CONTRIBUTING.md#verification).
