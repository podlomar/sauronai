# Task 4: Create src/config.ts with dotenv Loader

## Goal
Centralize env-var reading and validate required keys at startup.

## Reference
Plan section "File Responsibilities > src/config.ts".

## File to create
`/home/martin/personal/sauronai/src/config.ts`

## Requirements
- Import `"dotenv/config"` (side-effect import — populates `process.env`).
- Read:
  - `ANTHROPIC_API_KEY` (required — throw descriptive `Error` at module load time if missing/empty)
  - `PORT` (default `3000`, parse as number)
  - `MODEL` (default `"claude-sonnet-4-6"`)
- Export a single frozen object:
  ```ts
  export const config = {
    anthropicApiKey: string,
    port: number,
    model: string,
  } as const;
  ```
- Validation throws with a clear message like `"ANTHROPIC_API_KEY is required. Copy .env.example to .env and fill it in."` so the developer immediately knows what is wrong.

## Constraints
- No dependencies on other project modules (only `dotenv`).
- Because `module: NodeNext` is used, any relative import in this file (if added later) MUST end in `.js`.

## Definition of done
- File exists and type-checks.
- Importing `config` from another TS file (e.g. a scratch `console.log` in `src/index.ts`) with a missing `ANTHROPIC_API_KEY` throws at startup.
- With a valid `.env`, `config.port` and `config.model` have the expected defaults.
