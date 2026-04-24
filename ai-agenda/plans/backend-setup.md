# SauronAI Backend: TypeScript + Express + SSE + Claude API

## Context

Building a chat backend from scratch. The project is a blank git repo. Goal: a Node.js/Express server that streams Claude AI responses to clients via Server-Sent Events (SSE), supports Claude's tool-use (agentic loop), and tracks in-memory conversation history per session.

---

## File/Folder Tree

```
/home/martin/personal/sauronai/
├── .env                   # ANTHROPIC_API_KEY (not committed)
├── .env.example
├── .gitignore
├── package.json
├── tsconfig.json
└── src/
    ├── index.ts           # Express app bootstrap, starts HTTP server
    ├── router.ts          # Route definitions (POST /api/chat, session CRUD)
    ├── types.ts           # All shared TypeScript interfaces & types
    ├── config.ts          # dotenv loader, validates ANTHROPIC_API_KEY at startup
    ├── session-store.ts   # In-memory Map<sessionId, ChatMessage[]> singleton
    ├── claude-service.ts  # Anthropic SDK wrapper + agentic loop
    ├── sse-service.ts     # SSEWriter helper (formats + flushes SSE frames)
    └── tools.ts           # Tool definitions array + tool executor dispatcher
```

All source files are flat in `src/` — no subdirectories.

---

## Dependencies

### `package.json`
```json
{
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@anthropic-ai/sdk": "^0.91.0",
    "cors": "^2.8.6",
    "dotenv": "^17.4.2",
    "express": "^5.2.1",
    "uuid": "^14.0.0"
  },
  "devDependencies": {
    "@types/cors": "^2.8.19",
    "@types/express": "^5.0.6",
    "@types/node": "^25.6.0",
    "@types/uuid": "^11.0.0",
    "typescript": "^6.0.3",
    "tsx": "^4.21.0"
  }
}
```

### `tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "lib": ["ES2022"],
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "sourceMap": true,
    "noUncheckedIndexedAccess": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

**Note:** `module: NodeNext` requires `.js` extensions on all relative imports (e.g. `import { config } from "./config.js"`).

---

## Key TypeScript Interfaces (`src/types.ts`)

```ts
export type MessageRole = "user" | "assistant";

export interface ContentBlockText { type: "text"; text: string; }
export interface ContentBlockToolUse { type: "tool_use"; id: string; name: string; input: Record<string, unknown>; }
export interface ContentBlockToolResult { type: "tool_result"; tool_use_id: string; content: string; }
export type ContentBlock = ContentBlockText | ContentBlockToolUse | ContentBlockToolResult;

export interface ChatMessage {
  role: MessageRole;
  content: ContentBlock[] | string;
}

export type SSEEventType = "text_delta" | "tool_start" | "tool_result" | "message_stop" | "error";

export interface TextDeltaData { delta: string; }
export interface ToolStartData { tool_use_id: string; tool_name: string; input: Record<string, unknown>; }
export interface ToolResultData { tool_use_id: string; tool_name: string; result: string; }
export interface MessageStopData { session_id: string; stop_reason: string; }
export interface ErrorData { message: string; code?: string; }

export interface ToolDefinition {
  name: string;
  description: string;
  input_schema: {
    type: "object";
    properties: Record<string, { type: string; description: string }>;
    required?: string[];
  };
}

export interface ChatRequest {
  message: string;
  session_id?: string;
}
```

---

## Agentic Loop Flow

```
CLIENT                     EXPRESS SERVER                 CLAUDE API
  |                              |                             |
  | POST /api/chat               |                             |
  | { message, session_id? }     |                             |
  |----------------------------->|                             |
  |                         router.ts:                         |
  |                         - resolve/generate session_id      |
  |                         - SSEWriter(res) sets headers       |
  |                         - call runAgentLoop(...)            |
  |<--- SSE stream opens (200) --|                             |
  |                              |                             |
  |                         claude-service.ts:                 |
  |                         - append user msg to session        |
  |                         - while(true):                      |
  |                           anthropic.messages.stream(...)   |
  |                              |---------------------------->|
  |                              |<-- stream starts            |
  |<-- text_delta { delta }      |                             |
  |<-- text_delta { delta }      | (streaming text chunks)     |
  |          ...                 |                             |
  |                              |                             |
  |            [Claude calls tool: stop_reason = "tool_use"]   |
  |                              |                             |
  |<-- tool_start { id, name, input }                          |
  |                         - executeTool(name, input)          |
  |<-- tool_result { id, name, result }                        |
  |                         - append assistant + tool_result    |
  |                           msgs to session                   |
  |                         - loop continues →                 |
  |                              |---------------------------->|
  |                              |<-- new stream w/ tool result|
  |<-- text_delta { delta }      |                             |
  |          ...                 |                             |
  |                              |                             |
  |            [stop_reason = "end_turn"]                      |
  |                              |                             |
  |                         - append final assistant msg        |
  |<-- message_stop { session_id, stop_reason }                |
  |<-- SSE stream closes         |                             |
```

**Multi-tool calls:** Claude may return multiple `tool_use` blocks in one turn. Execute all via `Promise.all`, build a single user turn with all `tool_result` blocks, append as one `ChatMessage`.

**Client disconnect:** Listen to `req.on('close', ...)` and call `stream.abort()` to cancel the in-flight Anthropic request.

---

## File Responsibilities

### `src/config.ts`
- Import `dotenv/config`
- Read `ANTHROPIC_API_KEY`, `PORT` (default 3000), `MODEL` (default `claude-sonnet-4-6`)
- Throw at startup if `ANTHROPIC_API_KEY` is missing
- Export `config` object

### `src/session-store.ts`
- `SessionStore` class wrapping `Map<string, ChatMessage[]>`
- Methods: `getOrCreate(id)`, `append(id, msg)`, `delete(id)`, `list()`
- Export `sessionStore` singleton

### `src/sse-service.ts`
- `SSEWriter` class, constructed with Express `Response`
- Constructor sets SSE headers: `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `Connection: keep-alive`, `X-Accel-Buffering: no`
- Also calls `req.socket.setKeepAlive(true)` and `req.socket.setTimeout(0)`
- `send<T>(event: SSEEventType, data: T): void` — writes `event:\ndata:\n\n`
- `sendError(message, code?)` — wraps `send("error", ...)`
- `close(): void` — calls `res.end()`

### `src/tools.ts`
- Export `toolDefinitions: ToolDefinition[]`
- Include at minimum: `get_current_time` (IANA timezone param, returns locale string via `Intl`)
- `export async function executeTool(name, input): Promise<string>` — switch on name, throw on unknown

### `src/claude-service.ts`
- Create `Anthropic` client using `config.anthropicApiKey`
- `export async function runAgentLoop(sessionId, userMessage, writer): Promise<void>`
- Append user message to session
- `while (true)`:
  - Call `anthropic.messages.stream({ model, messages, tools, max_tokens: 8096 })`
  - `stream.on('text', delta => writer.send('text_delta', { delta }))`
  - Await `stream.finalMessage()` for `stop_reason`
  - If `end_turn`: append assistant msg, `writer.send('message_stop', ...)`, break
  - If `tool_use`: extract all tool_use blocks, `Promise.all(executeTool(...))`, send SSE events, build tool_result user turn, append both turns, continue loop
- Wrap in try/catch: `writer.sendError(...)` then `writer.close()`

### `src/router.ts`
- `POST /api/chat` — parse `ChatRequest`, resolve/generate `session_id`, init `SSEWriter`, call `runAgentLoop`, handle `req.on('close')`
- `GET /api/sessions/:id/history` — return JSON message array
- `DELETE /api/sessions/:id` — clear session, return 204

### `src/index.ts`
- Import `config` (triggers env validation)
- Create Express app, add `cors()` and `express.json()` middleware
- Mount router
- `app.listen(config.port)`

---

## Environment Files

### `.env.example`
```
ANTHROPIC_API_KEY=sk-ant-your-key-here
PORT=3000
MODEL=claude-sonnet-4-6
```

### `.gitignore`
```
node_modules/
dist/
.env
*.js.map
```

---

## Setup & Run

```bash
npm install
cp .env.example .env
# add your ANTHROPIC_API_KEY to .env

npm run dev        # development with hot reload (tsx watch)
npm run build      # compile to dist/
npm run start      # run compiled output
npm run typecheck  # type-check without emitting
```

---

## Verification

1. `npm run dev` starts without errors on port 3000
2. `npm run typecheck` exits 0
3. Test basic streaming:
   ```bash
   curl -N -X POST http://localhost:3000/api/chat \
     -H "Content-Type: application/json" \
     -d '{"message": "What time is it in Tokyo?"}' \
     --no-buffer
   ```
   Expected SSE events: `text_delta` chunks → `tool_start` (get_current_time) → `tool_result` → more `text_delta` chunks → `message_stop`
4. Second request with the returned `session_id` confirms history is retained
5. Abort mid-stream and confirm no orphaned Anthropic API call (check server logs)
