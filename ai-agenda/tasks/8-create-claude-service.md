# Task 8: Create src/claude-service.ts with Anthropic Wrapper and Agentic Loop

## Goal
Implement the core agentic loop: stream Claude output to the client via SSE, execute tool calls, feed results back, and repeat until Claude returns `stop_reason === "end_turn"`.

## Reference
Plan sections "Agentic Loop Flow" and "File Responsibilities > src/claude-service.ts". The flow diagram in the plan is the authoritative contract.

## File to create
`/home/martin/personal/sauronai/src/claude-service.ts`

## Requirements

### Imports
- `Anthropic` from `@anthropic-ai/sdk`
- `config` from `./config.js`
- `sessionStore` from `./session-store.js`
- `toolDefinitions`, `executeTool` from `./tools.js`
- `SSEWriter` from `./sse-service.js`
- `ChatMessage`, `ContentBlock`, `ContentBlockToolUse`, `ContentBlockToolResult` from `./types.js`

### Module-level client
```ts
const anthropic = new Anthropic({ apiKey: config.anthropicApiKey });
```

### Exported function
```ts
export async function runAgentLoop(
  sessionId: string,
  userMessage: string,
  writer: SSEWriter,
  signal: AbortSignal
): Promise<void>
```

### Behavior
1. Append `{ role: "user", content: userMessage }` to the session via `sessionStore.append`.
2. Wrap the whole loop in `try { ... } catch (err) { writer.sendError(...); } finally { writer.close(); }`.
3. Loop:
   - Call `anthropic.messages.stream({ model: config.model, max_tokens: 8096, system: "...", messages: sessionStore.getOrCreate(sessionId), tools: toolDefinitions }, { signal })`.
   - Subscribe to text deltas: `stream.on("text", (delta) => writer.send("text_delta", { delta }))`.
   - `const final = await stream.finalMessage();`
   - Extract `final.content` as `ContentBlock[]`.
   - If `final.stop_reason === "end_turn"` (or any non-tool stop reason):
     - Append `{ role: "assistant", content: final.content }` to session.
     - `writer.send("message_stop", { session_id: sessionId, stop_reason: final.stop_reason });`
     - `break;`
   - If `final.stop_reason === "tool_use"`:
     - Append `{ role: "assistant", content: final.content }` to session first (Anthropic requires the assistant turn that contains the `tool_use` blocks before the `tool_result` user turn).
     - Collect all `tool_use` blocks: `const toolUses = final.content.filter(b => b.type === "tool_use")`.
     - For each, emit `writer.send("tool_start", { tool_use_id, tool_name, input })`.
     - Execute in parallel: `const results = await Promise.all(toolUses.map(t => executeTool(t.name, t.input)))`.
     - For each result, emit `writer.send("tool_result", { tool_use_id, tool_name, result })`.
     - Build a single `ChatMessage { role: "user", content: ContentBlockToolResult[] }` containing all results and append once.
     - `continue;` the loop.
4. Cancellation: if `signal.aborted` is set at any yield point, stop cleanly. The `{ signal }` option passed to `messages.stream` makes the in-flight request abortable via `stream.abort()` / signal.

### Error handling
- Catch `AbortError` separately — do not send `error` SSE if the client deliberately disconnected; just close.
- Other errors: `writer.sendError(err.message, err.code)` then `writer.close()`.

## Constraints
- Do not store `tool_result` under `role: "assistant"` — it must be `role: "user"` per Anthropic's API.
- Multi-tool: results must be aggregated into ONE user turn with multiple `tool_result` content blocks (plan explicitly calls this out).
- `max_tokens: 8096` as specified in the plan.
- The loop has no artificial iteration cap; rely on Claude's `stop_reason` to exit.

## Definition of done
- File exists and type-checks.
- Manual verification deferred to Task 11 (full end-to-end curl).
