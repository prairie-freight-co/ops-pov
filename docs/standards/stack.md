# Stack standards

Confirm the commands against package.json and pyproject.toml once the app is scaffolded.

## Front end (`frontend/`)

- React + Vite + TypeScript, with strict mode on. Don't use `any` without a
  comment saying why.
- Dev: `npm run dev`. Build: `npm run build`. Test: `npm run test`.
- Only the Supabase publishable (anon) key may appear in front-end code or
  `VITE_*` variables.

## Back end (`backend/`)

- Python FastAPI, managed with uv. Use `uv run <cmd>` and `uv add <pkg>`, never
  `python3 ...` or `pip install`.
- Dev server: `uv run uvicorn app.main:app --reload`.
- Tests: `uv run pytest`.
- Use Pydantic models for request and response bodies.

## Supabase (`supabase/`)

- Make every schema change a new migration: `supabase migration new <name>`.
  Never edit a migration that has already been applied.
- Turn RLS on for every table, with explicit policies, in the same migration
  that creates the table.
- The Supabase service-role key is read only by the backend, from the env var
  `SUPABASE_SERVICE_ROLE_KEY`. It must never appear in `frontend/`, and never
  in any `VITE_`-prefixed variable (Vite exposes those to the browser). In
  deployed environments it is injected from the client's secret manager,
  chosen in `plan.md`.
- Local loop: `supabase start`, then `supabase db reset` to reapply the
  migrations and seed data.
