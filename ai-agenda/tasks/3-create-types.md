# Task 3: Create src/types.ts with Shared Interfaces

## Goal
Create the single source of truth for all shared TypeScript types used across the backend. Written first because every other module imports from it.

## Reference
See `/home/martin/personal/sauronai/ai-agenda/plans/backend-setup.md` section "Key TypeScript Interfaces".

## File to create
`/home/martin/personal/sauronai/src/types.ts`

## Required exports
Copy the full type set from the plan:
- `MessageRole = "user" | "assistant"`
- `ContentBlockText`, `ContentBlockToolUse`, `ContentBlockToolResult`
- Union `ContentBlock`
- `ChatMessage { role: MessageRole; content: ContentBlock[] | string }`
- `SSEEventType = "text_delta" | "tool_start" | "tool_result" | "message_stop" | "error"`
- SSE event data shapes: `TextDeltaData`, `ToolStartData`, `ToolResultData`, `MessageStopData`, `ErrorData`
- `ToolDefinition` (matching Anthropic's tool schema shape)
- `ChatRequest { message: string; session_id?: string }`

## Constraints
- File must have no runtime code, only `export` declarations.
- No imports required (all self-contained).
- Naming must match the plan exactly — downstream tasks rely on these names.

## Definition of done
- File exists with all listed exports.
- `npm run typecheck` passes.
