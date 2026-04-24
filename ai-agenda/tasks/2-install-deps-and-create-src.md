# Task 2: Install Dependencies and Create src/ Directory

## Goal
Run `npm install` to fetch dependencies and create the empty `src/` directory so subsequent tasks can add source files.

## Preconditions
- Task 1 is complete (`package.json`, `tsconfig.json`, `.gitignore`, `.env.example` exist).

## Steps
1. From `/home/martin/personal/sauronai`, run `npm install`.
2. Create the empty directory `/home/martin/personal/sauronai/src/`.
3. Create `/home/martin/personal/sauronai/.env` from `.env.example` (placeholder key is fine for now — real key required only at runtime). Remind the user to fill in a real `ANTHROPIC_API_KEY` before running `npm run dev`.

## Definition of done
- `node_modules/` exists and is gitignored.
- `package-lock.json` exists.
- `npm run typecheck` runs without crashing (may produce "no inputs" warning since `src/` is empty — that is expected).
- `src/` exists and is empty.
- `.env` exists locally but is NOT committed.
