# Configuration and scripts reference

Every environment variable, command and limit the project reads. Setup walkthroughs live elsewhere:
[getting started](tutorial-getting-started.md) for your machine, [DEPLOY-CHECKLIST.md](../deploy/DEPLOY-CHECKLIST.md) for
Vercel and Neon, [deploy/README.md](../deploy/README.md) for a Docker server.

## Environment variables

### Server (production and Vercel)

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `DATABASE_URL` | yes | none | Postgres connection string. On Neon use the **pooled** one (host contains `-pooler`) |
| `ALLOWED_ORIGIN` | yes | none | Exact browser origin(s) allowed to change data, comma-separated, for example `https://expenses.example.com`. `https`, no trailing slash. A request whose `Origin` header does not match is refused |
| `TRUST_PROXY` | no | socket address | `true` (Vercel), or comma-separated proxy addresses or CIDRs whose `X-Forwarded-For` is trusted. The PIN lockout uses this to see the real visitor. On Vercel the function defaults it to `true` |
| `RATE_LIMIT_PER_MINUTE` | no | `600` | Requests per IP per minute |
| `COOKIE_INSECURE_DEV` | no | off | `1` makes the session cookie plain `session` without `Secure`, for local http only |
| `HOST`, `PORT` | no | `127.0.0.1`, `3000` | Where `npm start` listens |
| `CRON_SECRET` | Vercel only | none | Bearer secret the monthly cleanup must present. Unset means the cleanup always answers `401` |
| `MIGRATIONS_DIR` | no | `db/migrations` next to the code | Where the SQL migration files are. The Vercel build sets it to its bundled copy |

### Local development

| Variable | Used by | Default | Meaning |
|---|---|---|---|
| `DEV_PIN` | `npm run dev:local` | `1234` on first run | Sets the PIN every time it is given. Without it the existing PIN is kept |
| `PGLITE_DIR` | `npm run dev:local` | `./.pglite-data` | Folder holding the local database. Copy it to work on a throwaway version |
| `PORT` | `npm run dev:local` | `3000` | API port. Binds to `127.0.0.1` |
| `ALLOWED_ORIGIN` | `npm run dev:local` | `http://localhost:5173` | Same meaning as above |
| `API_URL` | `npm run dev` in `web/` | `http://127.0.0.1:3000` | Where the Vite dev server forwards `/api` |

### Docker deploy (`.env`)

`DOMAIN`, `POSTGRES_PASSWORD`, the `RCLONE_CONFIG_*` lines, `BACKUP_REMOTE`, `BACKUP_KEEP_DAYS`, `BACKUP_INTERVAL_HOURS` and
`HEALTHCHECK_URL` are explained inline in [.env.example](../.env.example).

## Commands

Run from the folder shown.

| Folder | Command | What it does |
|---|---|---|
| `server/` | `npm run dev:local` | API on a file-backed PGlite database. No Postgres needed. Dev only |
| `server/` | `npm run dev` | API with a real Postgres, restarts on file changes (needs `DATABASE_URL` and `ALLOWED_ORIGIN`) |
| `server/` | `npm start` | Same, without watching. Runs pending migrations on start |
| `server/` | `npm test` | All server tests, on PGlite, no database needed |
| `server/` | `npm run typecheck` | TypeScript check |
| `server/` | `npm run reset-pin` | Asks for a new 4-digit PIN at a hidden prompt, clears every lockout and signs out every session. Needs `DATABASE_URL` |
| `web/` | `npm run dev` | The web app on `http://localhost:5173`, forwarding `/api` to the server |
| `web/` | `npm test` | Web tests (jsdom), no server needed |
| `web/` | `npm run typecheck`, `npm run build` | Type check, production build |
| repo root | `node deploy/build-vercel.mjs` | Builds the Vercel output (`.vercel/output`): static web app, the `/api` function, the import worker and the monthly cron entry |

## Limits and fixed rules

| Thing | Value |
|---|---|
| PIN | exactly 4 digits, hashed with argon2id |
| Wrong-PIN lockout | per IP, 5 failures then blocks of 1, 5, 15 and 60 minutes; across all IPs at most 30 failures per rolling hour |
| Session lifetime | 30 days, sliding (renewed at most once an hour) |
| Statement upload | PDF only (the bytes are checked, not the file name), at most 10 MB, parsed in a worker with a 30 second and 512 MB limit |
| Rows per import confirm | 2000 |
| Request body (JSON) | 1 MiB |
| Transactions per page | 50 |
| Category name | 1 to 60 characters, unique ignoring case; color `#rrggbb` |
| Description | up to 500 characters (recurring: 1 to 200) |
| Batch delete or restore | 1 to 500 ids per request |
| Trends window | 2 to 24 months (the app offers 6 and 12) |
| Deleted transactions | kept 24 hours for Undo, then removed |
| Time zone | Asia/Manila for "today" and "this month", whatever the server clock says |
| Currency | PHP, stored as integer centavos |

## Database

Migrations are numbered SQL files in `server/db/migrations`, each applied once in its own transaction and recorded in
`schema_migrations`: `001_init.sql` (categories, import batches, transactions, merchant rules), `002_auth.sql` (PIN,
sessions, lockout counters) and `003_recurring.sql` (recurring expenses). Tests run the same files on PGlite.
