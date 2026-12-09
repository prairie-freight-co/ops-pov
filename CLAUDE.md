# ops-pov

Proof-of-value engagement for Prairie Freight Co. This is the client's repo and
may hold client data: keep every change scoped to the current spec, and don't
add speculative features.

## Stack

React (Vite + TypeScript) front end, Python FastAPI back end (uv), Supabase
(Postgres, auth, RLS, CLI migrations). Conventions and commands:

@docs/standards/stack.md

## AI-Native SDLC

Each stage commits an artifact to `docs/sdlc/`, and the next stage reads it:

1. `intent.md` - problem, users, outcomes, success criteria
2. `spec.md` - behaviour and acceptance criteria, in numbered sections
3. `plan.md` - implementation steps mapped to spec sections
4. `review-policy.md` - what a PR must satisfy before merge

Rules:
- Read the prior stage's artifact before starting a stage. Read `spec.md` and
  `plan.md` before writing code.
- Implement only what traces to a `spec.md` section. If a request isn't
  covered, update the spec first, on a `spec/` branch.
- If an artifact is missing, stale, or contradicts the request, stop and ask.
- Commit artifact changes separately from code changes.

## Git workflow

- `origin` is our fork; `upstream` is the client repo. PRs go from `origin`
  branches to `upstream/main`.
- Never push to `upstream`. Its push URL is disabled on purpose; never
  re-enable it.
- One branch per artifact or feature: `spec/`, `feat/`, `fix/`, `chore/`
  (e.g. `feat/shipment-tracking`).
- Small conventional commits: `feat:`, `fix:`, `docs:`, `chore:`, `test:`,
  `refactor:`.
- Every PR description names the spec section it implements (e.g.
  `Implements spec.md §3.2`) and meets `review-policy.md`.

## Conventions

- No emojis in code, logs, or print output.
- Keep README.md concise.
- Never commit secrets. Add new variables to `.env.example` with placeholders.
- Personal or machine-specific instructions go in `CLAUDE.local.md`, which is
  gitignored.
