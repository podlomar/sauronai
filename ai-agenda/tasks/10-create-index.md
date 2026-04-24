# Task 10: Create src/index.ts with Express App Bootstrap

## Goal
Entry point: create the Express app, apply middleware, mount the router, and start listening.

## Reference
Plan section "File Responsibilities > src/index.ts".

## File to create
`/home/martin/personal/sauronai/src/index.ts`

## Requirements

### Imports
- `express` (default) from `express`
- `cors` (default) from `cors`
- `config` from `./config.js` — import for side effect of env validation as well as the port value
- `router` from `./router.js`

### Behavior
```ts
const app = express();
app.use(cors());
app.use(express.json());
app.use(router);

app.listen(config.port, () => {
  console.log(`SauronAI backend listening on http://localhost:${config.port}`);
});
```

### Optional but recommended
- Basic process-level error hooks so unhandled rejections do not die silently:
  ```ts
  process.on("unhandledRejection", (err) => console.error("unhandledRejection:", err));
  ```

## Constraints
- Keep this file minimal — all business logic lives in other modules.
- Do not add any route definitions directly here; they live in `router.ts`.
- Import of `./config.js` happens first so env validation runs before anything else.

## Definition of done
- File exists and type-checks.
- `npm run dev` starts the server and logs the listening message.
- `curl http://localhost:3000/api/sessions/nonexistent/history` returns `[]` (or similar valid JSON) — confirms the app and router are wired correctly.
