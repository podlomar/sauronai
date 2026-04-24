# Task 11: Verify Build, Typecheck, and End-to-End Streaming

## Goal
Confirm the full backend works: compiles cleanly, type-checks, starts, streams Claude responses, invokes the `get_current_time` tool, retains session history, and aborts cleanly on client disconnect.

## Reference
Plan section "Verification" (the 5 listed checks).

## Preconditions
- All previous tasks complete.
- A real `ANTHROPIC_API_KEY` is present in `/home/martin/personal/sauronai/.env`.

## Checks to run

### 1. Typecheck
```bash
cd /home/martin/personal/sauronai
npm run typecheck
```
Expected: exits 0 with no output (or only warnings).

### 2. Build
```bash
npm run build
```
Expected: `dist/` is populated with `.js`, `.d.ts`, `.js.map` files. Exits 0.

### 3. Dev server starts
```bash
npm run dev
```
Expected log line: `SauronAI backend listening on http://localhost:3000`. No uncaught errors.

### 4. Streaming + tool use
In a second terminal:
```bash
curl -N -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What time is it in Tokyo?"}' \
  --no-buffer
```
Expected SSE event order (approximate):
- zero or more `text_delta` frames
- `tool_start` with `tool_name: "get_current_time"` and `input: { timezone: "Asia/Tokyo" }` (or similar)
- `tool_result` with a human-readable time string
- more `text_delta` frames
- final `message_stop` frame containing a `session_id`

Capture the returned `session_id` from the `message_stop` event.

### 5. Session history retained
```bash
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "And what time is it in Paris?", "session_id": "<SESSION_ID_FROM_STEP_4>"}' \
  --no-buffer
```
Expected: Claude responds with Paris time, and its reply may reference the previous Tokyo answer (proves history is in context).

### 6. History endpoint
```bash
curl http://localhost:3000/api/sessions/<SESSION_ID>/history
```
Expected: JSON array containing at least 4 messages (user, assistant-with-tool-use, user-with-tool-result, assistant-final) per turn.

### 7. Client abort
Start a new `curl -N` request, then press Ctrl+C mid-stream. Server logs should NOT show an unhandled error and should not keep a zombie Anthropic request open. The abort is driven by `req.on("close", () => controller.abort())` from Task 9.

### 8. Delete session
```bash
curl -X DELETE http://localhost:3000/api/sessions/<SESSION_ID>
```
Expected: HTTP 204, then `GET /api/sessions/<SESSION_ID>/history` returns `[]`.

## Definition of done
- Every check above passes.
- No TypeScript errors, no server crashes, no orphaned requests on disconnect.
- If any check fails, open a follow-up task describing the failure instead of marking this task done.
