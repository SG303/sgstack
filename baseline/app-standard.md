# App standard

Defaults for how my web apps are built, how they look and how they run, so that
a new app needs no extra prompting. They come from what works in the existing
apps (batzen, fitness-dash, life-hub, netdeck, scio, readframe).

- **New apps** follow every default below. Copy
  [`templates/tokens.css`](templates/tokens.css) for the design.
- **Existing apps** are aligned step by step, only when I ask for it. Keep
  their stack; do not rewrite an app to match this file.
- **Exceptions** are fine with a reason and my OK: one line under "Deviations
  from baseline" in the app's AGENTS.md, e.g.
  `- app-standard, navigation: sidebar, because it is a desktop tool.`
- **frontend-design**: for apps this file wins. The skill (or any other design
  guidance) must not pick its own fonts, colours, radii or navigation. Use it
  for what this file leaves open: layout of a page, charts, wording, polish.

## Architecture

| Topic | Default | Why |
| --- | --- | --- |
| Stack | SvelteKit (Svelte 5, TypeScript) with `adapter-node`: UI and server in one Node process | Svelte is in four of six apps; one language, one build, one container |
| Python backend | FastAPI, only when the app depends on a Python library (document parsing, device control) or is installed as a desktop tool. The UI is then SvelteKit with `adapter-static`, served by FastAPI | netdeck works this way; the UI stays the same in both variants |
| Processes | One. A second container needs a reason that one process cannot meet | Fewer parts to update, back up and debug |
| Styling | Plain CSS: `tokens.css` plus scoped Svelte styles. No Tailwind or component library in new apps | Four of six apps; the tokens already carry the look |
| Database | SQLite through the built-in driver (`node:sqlite`, `sqlite3`) and plain SQL, no ORM | Three of five database apps; no native module to compile |
| API | SvelteKit pages use `load` and form actions. JSON routes live under `/api/`; add them for a second client or for live updates, not up front | No API to maintain that nobody calls |

`node:sqlite` is still a release candidate in Node 26. Keep all access to it in
`db.ts`, so that it can be replaced in one place.

### Folders

| SvelteKit | FastAPI + SvelteKit | Content |
| --- | --- | --- |
| `src/routes/` | `frontend/src/routes/` | Pages; thin, no business logic |
| `src/lib/` | `frontend/src/lib/` | Domain logic as pure functions, unit tests next to it |
| `src/lib/components/` | `frontend/src/lib/components/` | Shared components |
| `src/lib/server/` | `app/` | Config, database, migrations, backup, login, external services |
| `e2e/` | `frontend/e2e/` | Playwright tests of the main flows |
| `scripts/` | `scripts/` | Release helper, `docker-smoke.sh` |

### Data and migrations

- One file `$DATA_DIR/<app>.db`. On every connection: `journal_mode = WAL`,
  `foreign_keys = ON`, `busy_timeout = 5000`.
- Migrations are numbered, only go forward and run at startup, each in its own
  transaction, tracked in `PRAGMA user_version`. Never edit a released one.
- Back up the database before pending migrations run. If that backup fails, the
  app does not start.
- Points in time are UTC in ISO 8601, calendar days `YYYY-MM-DD`, money integers
  in the smallest unit.
- Uploads and other files live in their own folder in `DATA_DIR`.

### Configuration

- Environment variables, read and validated once at startup in `config.ts` or
  `config.py`; an invalid value stops the start with a clear message.
- Same names in every app: `PORT`, `DATA_DIR`, `TZ` (default `Europe/Zurich`),
  `BACKUP_DIR`, `BACKUP_KEEP`, `ALLOWED_HOSTS`.
- `.env.example` lists every variable with a comment and generic values.
- What I change while using the app is a setting in the UI, stored in the
  database. Secrets are never shown in full, logged or returned by the API.

### Health, login and requests

- `GET /api/health` needs no login and answers
  `{"status": "ok", "version": "1.2.3"}`, or 503 when the database does not
  respond. It never contains data.
- **No login by default.** These are single-user apps, reachable only from the
  private network. Add a login when somebody else on that network must not see
  or change the data. Then copy the approach of batzen (`auth.ts`): first start
  creates the account, scrypt hash, server-side session, HttpOnly cookie.
- Without a login the app answers only to loopback and the host names in
  `ALLOWED_HOSTS`, which stops other websites from reaching it through DNS
  rebinding.
- Requests that change something need an `Origin` header whose host matches the
  `Host` header. In SvelteKit this check replaces the built-in one, which
  assumes HTTPS (see `hooks.server.ts` in batzen).
- Security headers in every app: a strict Content Security Policy (own origin
  only), `nosniff`, no framing. Fonts, icons and scripts are bundled; the
  browser contacts no other host.

## Design

The look is quiet: neutral grey surfaces, open lists with hairlines, one accent
colour, one typeface. The content is what stands out. All values are in
[`templates/tokens.css`](templates/tokens.css); components use the tokens and
never raw colours.

| Topic | Default |
| --- | --- |
| Typeface | Onest (`@fontsource-variable/onest`) for everything, with equal-width digits. Weights 400, 500 for labels, 600 for emphasis and headings. Clear in German dates and amounts, where Instrument Sans closes up `2.1.2027` |
| Light and dark | Both, always. The system decides; the settings can pin one (`data-theme` on `<html>`, applied before the first paint) |
| Accent | One per app, set as `--accent` from the tested pairs in the template; a new app takes a free one. For the main button, the active tab, focus and selection, not for decoration |
| State colours | `--critical`, `--warn`, `--good`, always with a word or an icon |
| Spacing | 4 px steps. Side gutter 20 px, from 640 px on 32 px |
| Width | Page up to 64 rem, forms and running text up to 42 rem |
| Shape | Fields 10 px, panels and sheets 14 px, buttons and chips fully round. Shadows only on overlays |
| Icons | Lucide (`@lucide/svelte`), 20 px, stroke 1.75 |

### Building blocks

- **Page title**: the one large text of a page. An overview opens with a
  sentence that gives the answer ("Drei Vorräte laufen diese Woche ab."), other
  pages with their name. No label above it.
- **Buttons**: one main button per view (accent, filled), secondary ones with an
  outline, delete as red text with an icon. The label says what happens
  ("Artikel erfassen"), and the confirmation uses the same word.
- **Lists**: rows on the page background, separated by hairlines, not one card
  per entry. Name in 600, details below in `--ink-2`, the value on the right.
  The whole row is the click target, at least 56 px high.
- **Panels**: `--surface` without a border, for a form or details next to a
  list. Never a panel inside a panel.
- **Forms**: label above the field, one column, short related fields side by
  side. An error appears below its field and says how to fix it; entries are
  kept.
- **Overlays**: a sheet from the bottom on the phone, a centred dialog on the
  PC, both as `<dialog>`.
- **Empty state**: what is missing, how it gets filled, and the button for it.
- **Feedback**: a short toast after saving. Deleting offers undo; what cannot be
  undone asks first.

### Navigation

- Phone (below 768 px): fixed tab bar at the bottom with icon and word, at most
  five entries; the fifth is "Mehr" when there are more.
- PC (from 768 px): the same entries, same order, as text in a bar at the top.
- Logo and app name on the left lead to the start page. Theme and settings are
  icons on the right; the version is shown in the settings.
- Every page and every open detail has its own URL; the back button works.

### Phone, PC and accessibility

- Design for 412 px first, then widen. On the PC, use the width for a list with
  its details next to it, not for longer lines. Nothing scrolls sideways from
  320 px on.
- Click targets are 44 px. Everything works by keyboard, with visible focus.
- WCAG 2.2 AA: 4.5:1 for text, 3:1 for field borders, zoom allowed,
  `prefers-reduced-motion` respected, a skip link, a label on every icon button.
- Installable: web manifest, icons, `theme-color` for light and dark. Offline
  support only when the app is really used without a connection.

### Language

German with Swiss spelling (`lang="de-CH"`, "ss", never "ß"), informal "du",
Swiss formats through `Intl` (`1’240.50`, `2.1.2027`). Only one language, no
translation layer. Code, docs and logs stay English (global rules).

## Operation

| Topic | Default |
| --- | --- |
| Image | Multi-stage build, slim base image, runs as UID 1000, released to GHCR ([tool canon](tools.md)) |
| Hardening | Read-only root file system with `/tmp` as tmpfs, all capabilities dropped, `no-new-privileges` |
| Data | Everything that must survive is in `/data`, on a named volume `<app>-data` |
| Port | 3000 in the container (FastAPI: 8000); the host port comes from `.env` |
| Healthcheck | In the Dockerfile, calls `/api/health` with the runtime itself, no `curl` |
| Logs | stdout and stderr, one line per event, UTC time and level; no secrets, no personal content |
| Smoke test | `scripts/docker-smoke.sh` starts the image with this hardening in CI, waits for "healthy" and checks that data survives a restart |

```yaml
services:
  app:
    image: ghcr.io/sg303/app:${APP_VERSION:?set APP_VERSION in .env}
    restart: unless-stopped
    env_file: .env
    ports:
      - "${HOST_PORT:-3000}:3000"
    volumes:
      - app-data:/data
    read_only: true
    tmpfs:
      - /tmp
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true

volumes:
  app-data:
```

### Backup

- The app backs up its own database every day with `VACUUM INTO` (Python:
  `Connection.backup`), checks the copy with `PRAGMA integrity_check` and keeps
  the last 14.
- Target is `/data/backups`; `BACKUP_DIR` can point to a mount on another
  device. Copying to a second device is the host's job.
- The settings show when the last backup ran and whether it failed.
- README.md has the restore steps and says which files are not included.

### Reverse proxy

- The app speaks plain HTTP and works both directly (`http://<ip>:<port>`) and
  behind a proxy with HTTPS, at the root of its own host name.
- It does not rely on `X-Forwarded-*`: the proxy passes the `Host` header
  through, and the `Origin` header shows whether the browser uses HTTPS, which
  decides about `Secure` cookies. An app that does need these headers accepts
  them only from the addresses in `TRUSTED_PROXIES` (see life-hub).
- Test sign-in and saving both directly and behind an HTTPS proxy.
- Restricting access to the private network happens at the proxy or firewall.
  Without a login, README.md says so clearly.
