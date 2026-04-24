# Task 6: Create src/sse-service.ts with SSEWriter Helper

## Goal
Encapsulate all SSE framing logic behind a small, reusable writer that the router and claude-service can use without duplicating header and frame-formatting code.

## Reference
Plan section "File Responsibilities > src/sse-service.ts".

## File to create
`/home/martin/personal/sauronai/src/sse-service.ts`

## Requirements
- Imports:
  - `Request`, `Response` from `express`
  - `SSEEventType` and the SSE data interfaces from `./types.js`
- Export class `SSEWriter`:
  - Constructor `(req: Request, res: Response)`:
    - Set response headers:
      - `Content-Type: text/event-stream`
      - `Cache-Control: no-cache`
      - `Connection: keep-alive`
      - `X-Accel-Buffering: no`
    - Call `res.flushHeaders()` so the client sees the 200 immediately
    - Call `req.socket.setKeepAlive(true)` and `req.socket.setTimeout(0)` to prevent idle-timeout mid-stream
    - Store `res` as a private field
  - `send<T>(event: SSEEventType, data: T): void` — writes the frame in the exact format:
    ```
    event: <event>\n
    data: <JSON.stringify(data)>\n
    \n
    ```
  - `sendError(message: string, code?: string): void` — thin wrapper around `send("error", { message, code })`
  - `close(): void` — calls `res.end()` (idempotent — guard against calling twice)

## Constraints
- No behavior beyond formatting and header setup — the agent loop decides when and what to send.
- Do not swallow errors from `res.write`; let them propagate so the caller can handle a disconnected client.

## Definition of done
- File exists and type-checks.
- A minimal manual test (curl against a throwaway route that uses `SSEWriter`) shows correct `event:`/`data:` lines and immediate response headers.
