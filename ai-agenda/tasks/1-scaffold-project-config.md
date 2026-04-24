# Task 1: Scaffold Project Config Files

## Goal
Create the top-level project configuration files so the repo can install dependencies, compile TypeScript, and load env vars. No source files yet.

## Reference
See `/home/martin/personal/sauronai/ai-agenda/plans/backend-setup.md` (sections: "Dependencies", "Environment Files").

## Files to create

### `/home/martin/personal/sauronai/package.json`
- `"type": "module"` — ESM
- Scripts: `dev` (`tsx watch src/index.ts`), `build` (`tsc`), `start` (`node dist/index.js`), `typecheck` (`tsc --noEmit`)
- Dependencies (use exact versions from the plan):
  - `@anthropic-ai/sdk: ^0.91.0`
  - `cors: ^2.8.6`
  - `dotenv: ^17.4.2`
  - `express: ^5.2.1`
  - `uuid: ^14.0.0`
- DevDependencies:
  - `@types/cors: ^2.8.19`
  - `@types/express: ^5.0.6`
  - `@types/node: ^25.6.0`
  - `@types/uuid: ^11.0.0`
  - `typescript: ^6.0.3`
  - `tsx: ^4.21.0`

### `/home/martin/personal/sauronai/tsconfig.json`
Copy exactly from the plan:
- `target: ES2022`
- `module: NodeNext`
- `moduleResolution: NodeNext`
- `lib: ["ES2022"]`
- `outDir: dist`, `rootDir: src`
- `strict: true`, `esModuleInterop: true`, `skipLibCheck: true`
- `forceConsistentCasingInFileNames: true`, `resolveJsonModule: true`
- `declaration: true`, `sourceMap: true`, `noUncheckedIndexedAccess: true`
- `include: ["src/**/*"]`, `exclude: ["node_modules", "dist"]`

### `/home/martin/personal/sauronai/.gitignore`
```
node_modules/
dist/
.env
*.js.map
```

### `/home/martin/personal/sauronai/.env.example`
```
ANTHROPIC_API_KEY=sk-ant-your-key-here
PORT=3000
MODEL=claude-sonnet-4-6
```

## Definition of done
- All four files exist with the exact content specified in the plan.
- `.env` is not committed (ignored by `.gitignore`).
- No `src/` directory yet — that comes in the next task.
