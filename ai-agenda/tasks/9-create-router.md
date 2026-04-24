# Task 9: Create src/router.ts with Chat and Session Endpoints

## Goal
Wire HTTP routes to the agent loop and session store. Handles session-id resolution, SSE setup, and client-disconnect cleanup.

## Reference
Plan section "File Responsibilities > src/router.ts".

## File to create
`/home/martin/personal/sauronai/src/router.ts`

## Requirements

### Imports
- `Router`, `Request`, `Response` from `express`
- `v4 as uuidv4` from `uuid`
- `sessionStore` from `./session-store.js`
- `runAgentLoop` from `./claude-service.js`
- `SSEWriter` from `./sse-service.js`
- `ChatRequest` from `./types.js`

### Exported router
```ts
export const router = Router();
```

### Routes

1. `POST /api/chat`
   - Parse `req.body` as `ChatRequest`.
   - Validate `message` is a non-empty string; return 400 JSON `{ error: "message is required" }` otherwise (before opening SSE).
   - Resolve `sessionId = req.body.session_id ?? uuidv4()`.
   - Construct `const writer = new SSEWriter(req, res)`.
   - Create `const controller = new AbortController()` and pass `controller.signal` into `runAgentLoop`.
   - `req.on("close", () => controller.abort())` — cancels the in-flight Anthropic request on client disconnect.
   - `await runAgentLoop(sessionId, message, writer, controller.signal)` — note `runAgentLoop` closes the writer itself in `finally`.

2. `GET /api/sessions/:id/history`
   - Look up via `sessionStore.getOrCreate(id)` (or a `has`-guarded read — the plan uses `getOrCreate`, acceptable).
   - Return JSON array of messages.

3. `DELETE /api/sessions/:id`
   - Call `sessionStore.delete(id)`.
   - Return `res.status(204).end()`.

## Constraints
- Do NOT `await` anywhere that would let Express think the response is done before SSE frames flush.
- Validation errors for `POST /api/chat` must respond with a regular JSON 400 — never open an SSE stream for a known-bad request.
- Remember `module: NodeNext` — all local imports end in `.js`.

## Definition of done
- File exists and type-checks.
- Router exports a single `Router` instance ready to be mounted in `src/index.ts`.
