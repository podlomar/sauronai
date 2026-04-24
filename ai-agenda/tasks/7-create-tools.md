# Task 7: Create src/tools.ts with Tool Definitions and Executor

## Goal
Define the tool catalog exposed to Claude and implement the dispatcher that runs tools when Claude calls them.

## Reference
Plan section "File Responsibilities > src/tools.ts". Also "Key constraints" in the task brief — `get_current_time` MUST use `Intl` with an IANA timezone parameter.

## File to create
`/home/martin/personal/sauronai/src/tools.ts`

## Requirements

### Exports
1. `toolDefinitions: ToolDefinition[]` — at minimum one tool:
   ```ts
   {
     name: "get_current_time",
     description: "Get the current date and time for a given IANA timezone.",
     input_schema: {
       type: "object",
       properties: {
         timezone: {
           type: "string",
           description: "IANA timezone identifier, e.g. 'America/New_York', 'Asia/Tokyo', 'UTC'."
         }
       },
       required: ["timezone"]
     }
   }
   ```
2. `async function executeTool(name: string, input: Record<string, unknown>): Promise<string>`:
   - `switch (name)`:
     - `case "get_current_time"`: read `input.timezone` (validate it is a non-empty string), return `new Date().toLocaleString("en-US", { timeZone })` — wrap in try/catch so an invalid IANA id becomes a descriptive error string rather than a thrown exception that kills the stream.
     - `default`: `throw new Error(\`Unknown tool: \${name}\`)`
   - Return a **string** — Claude's `tool_result` block expects string content.

### Imports
- `ToolDefinition` from `./types.js`.

## Constraints
- Use `Intl.DateTimeFormat` or `Date.toLocaleString` with `{ timeZone }` — do NOT rely on any third-party date lib.
- Tool executor must be async (some future tools will be async) even though `get_current_time` is synchronous.
- Input validation lives inside each case branch, not in a shared validator — keeps tools independent.

## Definition of done
- File exists and type-checks.
- Unit-level sanity: `await executeTool("get_current_time", { timezone: "Asia/Tokyo" })` returns a readable string.
- `await executeTool("bogus", {})` rejects with `Unknown tool: bogus`.
