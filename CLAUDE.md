# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start dev server on port 8088
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

There is one test file: `services/games/digitManipulationService.test.ts`. No test runner is configured — run it manually if needed.

## Architecture

This is a **Next.js 15 App Router** project (TypeScript) for a multi-game competition platform. The backend enforces a strict 4-layer architecture — violating this is not acceptable:

```
app/api/**/route.ts  →  controllers/  →  services/  →  lib/repositories/  →  PostgreSQL (via pg pool)
```

**Layer rules (enforced, not optional):**
- **Routes** (`app/api/`): HTTP method dispatch only. No business logic.
- **Controllers** (`controllers/`): Parse request, validate input (via `validators/`), format response. Never query DB.
- **Services** (`services/`): All business logic and orchestration. Never read `Request` objects.
- **Repositories** (`lib/repositories/`): All DB queries via native `pg` driver. No business logic.

There are two stale directories — `repos/` and `repositories/` — at the root. They are not used by the application. The canonical repository layer is `lib/repositories/`.

## Key Patterns

**Error responses** must use this exact format:
```json
{ "error": "ERROR_CODE", "message": "Human readable message" }
```

**Game state** is always derived from the database — never held in application memory. Every endpoint that communicates game state to the frontend must go through `services/teamGameStateResolver.ts`, which returns a `ResolvedTeamState` (`teamState` + `messageCode`). The frontend maps `messageCode` → UI screen via `lib/gameMessages.ts`.

**In-process cache:** `lib/gameCache.ts` provides a 10-second TTL cache for rarely-changing game data (e.g., static round content). Use it only for data that does not affect state transitions.

**Adding a new game type:**
1. Create `services/games/<newGame>Service.ts` with `start*`, `get*Round`, `start*ForTeam`, and `submit*` handlers.
2. Register all handlers in `services/gameService.ts` (four switch blocks: `getStartGameHandler`, `getCurrentRoundHandler`, `getTeamStartHandler`, and the submission dispatcher).
3. Add corresponding repository functions in `lib/repositories/`.

**Validators** (`validators/`) use Zod v4 and are called from controllers before invoking services.

**Admin actions** must be logged to the `admin_logs` table via the repository layer.

## Game State Machine

```
NOT_STARTED → ACTIVE ⇄ PAUSED → ENDED
```

Team-level states (from `teamGameStateResolver`): `IN_PROGRESS` → `COMPLETED` | `FAILED` | `TIME_OVER`.
Priority (strict): `COMPLETED` > `FAILED` > `TIME_OVER` > `IN_PROGRESS`.

## Auth & Session

- Cookie-based JWT sessions via `lib/auth.ts` and `lib/cookies.ts`
- Global middleware (`middleware.ts`) handles: feature-flag blocking, JWT verification, role-based auth (`admin` vs `team`), and CSRF protection (Origin header check on mutating requests)
- Supabase is used for **Realtime** session monitoring only — all data queries go through native `pg`
- Rate limiting on login: 5 attempts / 15 min / IP (`lib/rateLimit.ts`)

## Feature Flags

`lib/features.ts` controls route availability. Set `RESTRICT_MODE=true` to disable all features (pre-event lockdown). In development (`NODE_ENV !== "production"`) all features are always enabled.

## Frontend State

Redux Toolkit (`store/`) manages client state. Slices: `authSlice`, `gamesSlice`, `adminGamesSlice`, `adminTeamsSlice`, `teamSlice`. Realtime updates from Supabase are handled in `hooks/useRealtimeSubscriptions.ts` and `hooks/useTeamRealtimeSubscriptions.ts`.

## Database

PostgreSQL accessed via `pg` pool (`lib/db.ts`): 5 max connections, 15s statement timeout. Key tables: `teams`, `members`, `games`, `rounds`, `team_round_progress`, `submissions`, `reward_words`, `team_game_results`, `admin_logs`. See `DATABASE_SCHEMA.md` for full schema.

## Key Environment Variables

| Variable | Purpose |
|---|---|
| `PG_HOST`, `PG_USER`, `PG_PASSWORD`, `PG_PORT`, `PG_DATABASE` | PostgreSQL connection |
| `JWT_SECRET` | Token signing |
| `ADMIN_STRINGS` | Comma-separated admin usernames |
| `ADMIN_PASS` | Comma-separated admin passwords (index-matched) |
| `RESTRICT_MODE` | `"true"` to disable all features |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase Realtime client |

## Docs

- `ARCHITECTURE.md` — Layer overview
- `Backend_Architecture.md` — Detailed layer rules
- `DATABASE_SCHEMA.md` — Full schema
- `EXECUTION_FLOW.md` — Request lifecycle walkthroughs
- `GAME_ENGINE.md` — Game logic details
- `endpoint.md` — API endpoint reference
