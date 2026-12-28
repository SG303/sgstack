# App standard

Defaults for how my web apps are built, how they look and how they run, so that
a new app needs no extra prompting. They come from what works in the existing
apps (batzen, fitness-dash, life-hub, netdeck, scio, readframe).

This is a guardrail, not a law. It describes the normal case.

- **New apps** start from every default below. Copy
  [`templates/tokens.css`](templates/tokens.css) for the design.
- **Existing apps** are aligned step by step, only when I ask for it. Keep
  their stack; do not rewrite an app to match this file. Before a visible change
  is built, show me before and after pictures of that app and wait for my OK. No
  function gets lost on the way.
- **Deviating** is allowed with a short reason: one line under "Deviations from
  baseline" in the app's AGENTS.md, e.g.
  `- app-standard, database: files, because another tool reads them.`
- **Fixed rules** are the sections marked *(fixed)*. They protect access and
  data; an exception there needs my explicit OK first.
- **A better way** may replace a default. Propose it as a change to this file,
  so that all apps gain from it.
- **frontend-design**: for apps this file wins. The skill (or any other design
  guidance) must not pick its own fonts, colours, radii or navigation. Use it
  for what this file leaves open: layout of a page, charts, wording, polish.

New tools and dependencies still follow the global rules and
[`tools.md`](tools.md).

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
| `src/lib/i18n/` | `frontend/src/lib/i18n/` | Texts in German and English |
| `src/lib/server/` | `app/` | Config, database, migrations, backup, login, external services |
| `e2e/` | `frontend/e2e/` | Playwright tests of the main flows |
| `scripts/` | `scripts/` | Release helper, `docker-smoke.sh` |

### Data and migrations *(fixed)*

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
  `BACKUP_DIR`, `BACKUP_KEEP`, `APP_URL`.
- `.env.example` lists every variable with a comment and generic values.
- What I change while using the app is a setting in the UI, stored in the
  database. Secrets are never shown in full, logged or returned by the API.

### Health

`GET /api/health` needs no login and answers
`{"status": "ok", "version": "1.2.3"}`, or 503 when the database does not
respond. It never contains data.

### Login and requests *(fixed)*

- **Own login, always on.** Every app has a simple login of its own and works
  without any other service. Copy the approach of batzen (`auth.ts`): the first
  start creates the account, password hash with scrypt, random session token in
  an HttpOnly cookie, sessions stored on the server, attempts slowed down, a
  script to reset the password.
- Everything needs a session except the login, the first setup (only while no
  account exists), the health endpoint and static files.
- **Machines** (API clients, MCP) use their own tokens, never a session or the
  password. One token per client, with only the rights it needs, revocable,
  stored as a hash or in the environment.
- Requests from the browser that change something need an `Origin` header whose
  host matches the `Host` header. In SvelteKit this check replaces the built-in
  one, which assumes HTTPS (see `hooks.server.ts` in batzen).
- Security headers in every app: a strict Content Security Policy (own origin
  only), `nosniff`, no framing. Fonts, icons and scripts are bundled; the
  browser contacts no other host.
- An app that has no login as an accepted exception answers only to loopback and
  the host names in `ALLOWED_HOSTS` (see life-hub), and its README says so.

### Central sign-in (OIDC, optional) *(fixed)*

Off by default. It adds a second way to sign in and never replaces the own
login, so the app stays usable when the central service is down.

- On only when `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` and
  `APP_URL` are all set; when only some are set, the app does not start. The
  redirect address is built from `APP_URL`, never from request headers.
- Authorization code flow with PKCE, `state` and `nonce`, handled on the server.
  A maintained, certified library does discovery and token validation; never
  write that part yourself.
- Linking: sign in with the own login once, then choose "connect" in the
  settings. The app stores issuer and subject (`iss`, `sub`) with the account.
  It never matches by e-mail or name and never creates accounts on its own.
- After that the app issues its normal session. It asks only for the `openid`
  scope and does not store tokens of the central service.

## Design

One family in two shapes, taken from the two apps I like best. Graphite
surfaces, one monospace typeface, hairlines instead of boxes, colour only as a
signal. Beautiful means clear, not crowded: when in doubt, leave it out. All
values are in [`templates/tokens.css`](templates/tokens.css); components use the
tokens and never raw colours.

### Choosing the shape

| | Everyday (like life-hub) | Tool (like netdeck) |
| --- | --- | --- |
| For | Short, frequent visits, mostly on the phone: tasks, reading, learning, logging | Sitting down to work with many entries, mostly on the PC: tables, editing, analysis |
| PC | Sidebar and one inset surface; inside it a roomy page, often two columns, e.g. what to do on the left, content on the right | The same sidebar and surface; inside it a header, toolbar, grouped list and a details panel on the right |
| Density | Rows 52 px, text 15.5 px everywhere | Rows 36 px, text 13 px from 900 px width; the normal size on the phone |
| Phone | Tab bar at the bottom, one column | The same |

Set the tool shape with `data-shape="tool"` on `<html>`. Name the shape in the
app's AGENTS.md.

### Values

| Topic | Default |
| --- | --- |
| Typeface | JetBrains Mono (`@fontsource-variable/jetbrains-mono`) for everything, ligatures off. Weights 400, 500 for names, 600 for headings and buttons. Amounts and dates line up on their own |
| Longer text | From about three sentences on: `--text-read`, `--tracking-read` and `--leading-read` (slightly smaller and tighter, line height 1.6), at most 65 characters per line, left aligned, short paragraphs |
| Light and dark | Both, always. The system decides; the settings can pin one (`data-theme` on `<html>`, applied before the first paint) |
| Main button | `--fill`: near-black on light, near-white on dark, the same in every app |
| Accent | One per app, set as `--accent` from the tested pairs in the template. Only for small signals: logo, selection, progress, focus, the most important number, something new |
| State colours | `--critical`, `--warn`, `--good`, always with a word or a shape |
| Shape | Everyday: 8 to 10 px, sheets 20 px. Tool: 6 px, inset surface 8 px. Shadows only on overlays |
| Icons | Lucide (`@lucide/svelte`), stroke 1.75 |

### Building blocks

- **Start page**: logo in the accent colour and app name at the top, also on the
  phone, in place of a page title. Then exactly one number large, the one that
  matters most ("600 frei", "18 fällig"); all other figures small below it. A
  start page that is a list by nature (life-hub) needs no number.
- **Page title**: a short, plain name ("Posten"). No sentences and no slogans as
  headings, no label above it.
- **Buttons**: one main button per view, also while a form is open; then saving
  is the main button and the others step back. All other actions have an
  outline; switched on, they show it like a selection. Delete is red text with
  an icon and an outline. The label says what happens, and the confirmation uses
  the same word.
- **Selection**: the thick accent bar (3 px) means "selected" and nothing else:
  under tabs and segments, above the tab bar entry, left of the sidebar entry
  and the open row. It comes with a raised background or stronger text.
- **Links**: thin underline in `--soft`, never the accent bar.
- **Lists**: rows from edge to edge, separated by hairlines, not one card per
  entry. Name in 500, details below or beside it in `--soft`, the value on the
  right. The whole row is the click target. A total stands above its list.
- **Groups**: header row on `--surface-2`, clearly different from the rows in
  both themes, with count and sum; can be collapsed.
- **Details and forms**: beside the list on the PC, their own page or a sheet
  from the bottom on the phone. An edit page on the phone has no tab bar; saving
  stays reachable at the bottom instead. Label above the field, short related
  fields side by side. An error appears below its field and says how to fix it;
  entries are kept.
- **Empty state**: what is missing, how it gets filled, and the button for it.
- **Feedback**: a short toast after saving. Deleting offers undo; what cannot be
  undone asks first. Nothing moves on its own while I read.
- **Keys** (PC): frequent actions have a key, shown next to the button.

### Charts

- Colours `--chart-1` to `--chart-8` in this order. A category keeps its colour
  everywhere and does not change it when sorting or filtering. More than eight:
  group the rest as "Andere".
- Colour is never the only information: label the largest parts directly on the
  chart and show all values in a list or table.
- 2 px gaps between areas, one axis, quiet grid lines, text in `--ink` or
  `--soft`, never in the chart colour. State colours are not chart colours.

### Navigation

- Phone: tab bar with icon and word, at most five entries; the fifth is "Mehr"
  and holds the rest and the settings. What is due must be reachable without
  "Mehr".
- PC (from 900 px): sidebar with logo, app name and all entries, settings and
  version at the bottom. The same in both shapes.
- Focused work such as studying or an open chat hides the navigation and has a
  back button (Esc on the PC).
- Every page and every open detail has its own URL; the back button works.

### Phone, PC and accessibility

- Build for where it is used, and check both: 412 px and a wide PC window.
  Nothing scrolls sideways from 320 px on.
- Click targets are 44 px on the phone. Compact controls in the tool shape are
  at least 24 px. Everything works by keyboard, with visible focus.
- WCAG 2.2 AA: 4.5:1 for text, 3:1 for field borders, zoom allowed,
  `prefers-reduced-motion` respected, a skip link, a label on every icon button.
- Installable: web manifest, icons, `theme-color` for light and dark. Offline
  support only when the app is really used without a connection.

### Language

Every app speaks German and English from the start.

- One file per language with the same keys: `src/lib/i18n/de.ts` and `en.ts`.
  `en` has the type of `de`, so a missing text fails the type check. Texts with
  values or plurals are small functions; no library.
- The choice is a setting stored in a cookie; without one the browser language
  decides, then German. The server renders in that language and sets `lang`.
  Keep the language per request, never in a global variable on the server.
- Formats come from `Intl` with `de-CH` and `en-CH`, so amounts look the same in
  both. German uses Swiss spelling ("ss", never "ß") and "du".
- URLs, codes in the API and stored values are English and do not change with
  the language. The server sends codes, the UI turns them into text. What I
  enter myself is never translated.
- Check both languages at 412 px: German words are longer.
- Code, docs and logs stay English (global rules).

## Operation

| Topic | Default |
| --- | --- |
| Image | Multi-stage build, slim base image, runs as UID 1000, released to GHCR ([tool canon](tools.md)) |
| Hardening *(fixed)* | Read-only root file system with `/tmp` as tmpfs, all capabilities dropped, `no-new-privileges` |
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

### Backup *(fixed)*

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
- The login does not make an app fit for the open internet. Access stays limited
  to the private network, at the proxy or firewall.
