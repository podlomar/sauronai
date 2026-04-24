# Task 5: Create src/session-store.ts with In-Memory Map Singleton

## Goal
Provide a module-level singleton that stores conversation history per session id. In-memory only — no persistence.

## Reference
Plan section "File Responsibilities > src/session-store.ts".

## File to create
`/home/martin/personal/sauronai/src/session-store.ts`

## Requirements
- Import `ChatMessage` from `./types.js` (note `.js` extension — required by `module: NodeNext`).
- Define and export class `SessionStore`:
  - Internal field: `private readonly sessions = new Map<string, ChatMessage[]>()`
  - `getOrCreate(id: string): ChatMessage[]` — returns existing array or creates new empty array and stores it
  - `append(id: string, msg: ChatMessage): void` — uses `getOrCreate` then pushes
  - `delete(id: string): boolean` — delegates to `Map.delete`
  - `list(): string[]` — returns `Array.from(sessions.keys())`
- Export a singleton instance: `export const sessionStore = new SessionStore();`

## Constraints
- Singleton is module-scoped — do not instantiate elsewhere.
- Methods must mutate the same `Map` instance so history persists across requests during the process lifetime.
- No external dependencies.

## Definition of done
- File exists and type-checks.
- A simple scratch test (e.g. REPL or throwaway line) confirms `append` then `getOrCreate` returns the appended message.
