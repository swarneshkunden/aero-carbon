# AeroCarbon

AeroCarbon is a carbon-footprint tracking web application. The current repository contains a Next.js frontend, an Express API, a SQLite database accessed through Prisma and the LibSQL adapter, and a WebSocket server for dashboard and device updates.

> **Project status:** AeroCarbon is currently a prototype/demo. Some dashboard values and real-time events are sample or simulated data. The implementation notes at the end of this README identify limitations visible in the current source. Do not interpret all displayed values as measured environmental impact.

## Contents

- [Current features](#current-features)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Application architecture](#application-architecture)
- [Local development setup](#local-development-setup)
- [Environment variables](#environment-variables)
- [Database](#database)
- [Run with Docker Compose](#run-with-docker-compose)
- [HTTP API](#http-api)
- [WebSocket events](#websocket-events)
- [Carbon calculation logic](#carbon-calculation-logic)
- [Tests and build commands](#tests-and-build-commands)
- [Current limitations and implementation notes](#current-limitations-and-implementation-notes)
- [License](#license)

## Current features

### Carbon dashboard

The homepage currently presents:

- Today's estimated emissions in kg CO₂e.
- A seven-day emissions chart with **Consumed** and **Saved** views.
- A carbon-garden visual and a community-impact slider.
- Suggested actions for transport, food, energy and water.
- A dashboard insight message.
- Navigation to sign-in, the footprint calculator, tracking and device connection pages.

The dashboard currently combines backend responses with fixed presentation/demo values. See [Current limitations and implementation notes](#current-limitations-and-implementation-notes) before treating these figures as real measurements.

### Carbon-footprint calculator

The calculator accepts:

- Electricity consumption in kWh.
- Natural-gas consumption in m³.
- Car travel in kilometres.
- Flight distance in kilometres.
- Number of meat-based meals.

It calculates a category-wise breakdown and a total estimated footprint in kg CO₂e. The current calculator performs this calculation in the frontend using the illustrative factors listed in [Carbon calculation logic](#carbon-calculation-logic).

### Energy tracking and devices

The tracking page provides a form for submitting manual energy readings and displays device and reading information. The device connection page lets the user choose an existing device or enter a device ID, submit a kWh reading and request device registration.

The backend accepts readings through an HTTP endpoint intended for an external device or integration. The repository does not currently include device firmware, automatic hardware discovery or a vendor-specific smart-meter integration.

### User accounts

The backend includes signup, sign-in and logout endpoints. Passwords are hashed with bcrypt. When Prisma and the database are available, user and session records are stored in the database. Signup also checks whether the email domain has MX records.

### Live updates

The backend creates an HTTP server and a WebSocket server on the same port. The frontend dashboard connects to the WebSocket server for initial dashboard information, device snapshots and emission-update events. Some of these messages are currently simulated rather than sourced from physical devices.

## Technology stack

| Area | Technologies in the current repository |
| --- | --- |
| Frontend framework | Next.js 16.2.7 |
| UI | React 19.2.4, TypeScript |
| Styling | Tailwind CSS 4 |
| Animation and charts | Framer Motion, Recharts |
| Icons | Lucide React |
| State library dependency | Zustand (installed; not central to the pages inspected) |
| Backend | Node.js, Express 5, TypeScript |
| Real-time communication | WebSocket (`ws`) |
| Database access | Prisma 7 with `@prisma/adapter-libsql` and `@libsql/client` |
| Local database default | SQLite file |
| Password hashing | bcrypt |
| Backend tests | Jest, ts-jest |
| Containers | Docker, Docker Compose |
| CI | GitHub Actions |

## Repository structure

```text
aerocarbon/
├── .env.example
├── .github/
│   └── workflows/
│       └── ci.yml
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── prisma.config.ts
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── migrations/
│   └── src/
│       ├── docsHtml.ts
│       ├── health.test.ts
│       └── index.ts
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── next.config.ts
│   ├── public/
│   └── src/
│       └── app/
│           ├── api/
│           │   ├── dashboard/
│           │   └── proxy/
│           ├── calculate/
│           ├── connect/
│           ├── signin/
│           ├── tracking/
│           ├── globals.css
│           ├── layout.tsx
│           └── page.tsx
└── docker-compose.yml
```

## Application architecture

At a high level, the current application is wired as follows:

1. The browser loads the Next.js frontend on port `3000`.
2. Frontend pages call the Express backend directly for some account operations and use the Next.js API proxy for selected device operations.
3. The Express API runs on port `4000` and exposes the HTTP routes listed below.
4. Prisma uses the configured LibSQL/SQLite database for users, sessions, devices and readings.
5. The WebSocket server shares the backend HTTP server and sends initial, device and emission-update messages to connected clients.

```text
Browser
  | HTTP
  v
Next.js frontend :3000
  | HTTP / API proxy               WebSocket
  v                                   |
Express API + WebSocket server :4000 <+
  |
  v
Prisma + LibSQL adapter
  |
  v
SQLite database file (default local setup)
```

## Local development setup

### Prerequisites

- Node.js 20.x (the Dockerfiles and current CI workflow specify Node 20).
- npm (included with Node.js).
- Git.
- Optional: Docker Desktop with Docker Compose.

### 1. Clone the repository

```bash
git clone https://github.com/swarneshkunden/aerocarbon.git
cd aerocarbon
```

### 2. Configure the backend environment

The backend loads environment variables with `dotenv`. For local development, create `backend/.env`:

```dotenv
DATABASE_URL="file:./prisma/dev.db"
FRONTEND_ORIGIN="http://localhost:3000"
PORT=4000
API_KEY=
EMISSION_FACTOR=0.45
NODE_ENV=development
```

The root `.env.example` contains the same backend variable names. Keep `API_KEY` empty for the current local setup; the API-key middleware needs correction before it is safe to enable (see [Current limitations and implementation notes](#current-limitations-and-implementation-notes)).

### 3. Install dependencies and start the backend

From the repository root:

```bash
cd backend
npm ci
npx prisma generate
npx prisma migrate deploy
npm run dev
```

The backend should listen on:

- API base: `http://localhost:4000`
- Health check: `http://localhost:4000/health`
- Interactive API documentation: `http://localhost:4000/docs`

Keep this terminal open while using the application.

### 4. Install dependencies and start the frontend

Open a second terminal at the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Open `http://localhost:3000` in a browser.

The current frontend code defaults to `http://localhost:4000` for API calls and `ws://localhost:4000` for WebSocket connections when the corresponding public environment variables are not set.

If the backend runs at a different local address, create `frontend/.env.local`:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:4000
NEXT_PUBLIC_WS_URL=ws://localhost:4000
```

Restart the frontend dev server after changing environment variables.

## Environment variables

### Backend

| Variable | Purpose | Current default / behavior |
| --- | --- | --- |
| `DATABASE_URL` | LibSQL/SQLite connection string used by Prisma | `file:./prisma/dev.db` when unset in backend code/config |
| `FRONTEND_ORIGIN` | Origin allowed by backend CORS | `http://localhost:3000` |
| `PORT` | Backend HTTP and WebSocket port | `4000` |
| `API_KEY` | Intended API-key check for selected routes | Empty means no key is configured; middleware issue is documented below |
| `EMISSION_FACTOR` | kg CO₂e calculated per kWh by the device-reading endpoint | `0.45` |
| `NODE_ENV` | Runtime mode; affects the `secure` session-cookie option | Use `development` locally |

### Frontend

| Variable | Purpose | Current default / behavior |
| --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | Backend base URL used by frontend API calls | `http://localhost:4000` |
| `NEXT_PUBLIC_WS_URL` | WebSocket URL used by the dashboard | `ws://localhost:4000` for local HTTP development |
| `NEXT_PUBLIC_API_KEY` | Key read by current frontend code for selected requests | Do not store a secret here; `NEXT_PUBLIC_*` values are exposed to the browser |

The Next.js proxy also checks a server-side `API_KEY`. Review the API-key handling and middleware before enabling protection. A secret should not be put in a public `NEXT_PUBLIC_*` variable.

## Database

The Prisma schema is at `backend/prisma/schema.prisma`. It currently defines four models:

- **User** — email, optional name, bcrypt password hash, and timestamps.
- **Session** — session token, user relation, expiry and creation time.
- **Device** — external device ID, name, status, last-seen time, optional current power and optional user relation.
- **Reading** — device relation, optional user relation, kWh, calculated kg CO₂e and timestamp.

Migrations are stored under `backend/prisma/migrations`.

Apply checked-in migrations from the `backend` directory:

```bash
npx prisma migrate deploy
```

Regenerate the Prisma client after dependency installation or schema changes:

```bash
npx prisma generate
```

The default local connection string is `file:./prisma/dev.db`. Keep the database file and migrations if you want to retain local account, device and reading data.

## Run with Docker Compose

The root `docker-compose.yml` defines two services:

- **backend** — built from `./backend`, exposes port `4000`, and mounts the named `backend-data` volume at `/app/prisma` for database persistence.
- **frontend** — built from `./frontend`, exposes port `3000`, and receives `NEXT_PUBLIC_API_URL=http://backend:4000`.

From the repository root:

```bash
docker compose up --build
```

The current Compose file does not run Prisma migrations automatically. After the backend container starts, apply the migrations:

```bash
docker compose exec backend npx prisma migrate deploy
```

Then open `http://localhost:3000`.

Stop the services with:

```bash
docker compose down
```

The named `backend-data` volume is retained by `docker compose down`. To remove the database volume as well, Docker supports `docker compose down -v`; do this only when you intentionally want to delete the persisted database data.

> **Docker networking note:** The Compose file sets the public frontend variable `NEXT_PUBLIC_API_URL` to the Docker service hostname `backend`. That hostname is resolvable between containers, but not normally by a user's browser. The current frontend has some browser-side requests that use this variable directly. Validate and adjust the API URL/proxy arrangement before relying on the Compose deployment in a browser.

## HTTP API

The backend currently defines these routes in `backend/src/index.ts`:

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Returns backend health status and a timestamp. |
| `GET` | `/docs` | Serves the backend's HTML API documentation. |
| `POST` | `/api/signup` | Validates the email domain, hashes the password, creates a user and creates a session when the database is available. |
| `POST` | `/api/signin` | Verifies the password and creates a session. |
| `POST` | `/api/logout` | Deletes the current session and clears the session cookie. |
| `GET` | `/api/dashboard` | Returns dashboard emissions, weekly data, a rule-based suggestion and an air-quality label. |
| `POST` | `/api/connect-device` | Accepts a kWh reading, calculates kg CO₂e, stores the reading and can register/update a device. |
| `GET` | `/api/devices` | Returns device records. |
| `DELETE` | `/api/devices/:externalId` | Deletes a device and its associated readings. |
| `GET` | `/api/readings` | Returns up to the latest 100 readings. |

### Example: submit an energy reading

`POST /api/connect-device`

Request body:

```json
{
  "deviceId": "main-meter",
  "kwh": 1.25,
  "registerDevice": true
}
```

The backend uses `EMISSION_FACTOR` (default `0.45`) and calculates:

```text
kgCO2e = kWh × EMISSION_FACTOR
```

The response includes the device ID, submitted kWh, calculated kg CO₂e, timestamp and factor. The route also accepts an optional timestamp.

**Important:** This route is currently attached to the API-key middleware described in [Current limitations and implementation notes](#current-limitations-and-implementation-notes). Fix that middleware before relying on the endpoint.

## WebSocket events

The WebSocket server shares the backend HTTP server and, in a local setup, is available at `ws://localhost:4000`.

| Event type | Purpose |
| --- | --- |
| `INIT` | Initial dashboard values, including active-user and live-emissions-saved figures. |
| `DEVICES` | Current device snapshot, sent on connection and periodically. |
| `EMISSION_UPDATE` | Periodic emissions-saved increment with a timestamp. |

The current backend sends an `EMISSION_UPDATE` with a randomly generated increment every five seconds. It is simulated data, not a measurement from connected hardware.

## Carbon calculation logic

### Device-reading endpoint

The backend calculates estimated emissions using:

```text
kgCO2e = kWh × EMISSION_FACTOR
```

The default `EMISSION_FACTOR` is `0.45 kg CO₂e per kWh`. It can be changed in the backend environment.

### Frontend calculator

The calculator currently uses these hardcoded illustrative factors:

| Input | Factor in current code | Unit |
| --- | ---: | --- |
| Electricity | 0.45 | kg CO₂e / kWh |
| Natural gas | 2.0 | kg CO₂e / m³ |
| Car travel | 0.20 | kg CO₂e / km |
| Flight distance | 0.255 | kg CO₂e / km |
| Meat-based meals | 3.3 | kg CO₂e / meal |

These factors are defined in `frontend/src/app/calculate/page.tsx`. The UI describes them as illustrative and says authoritative factors should replace them for production. They should not be described as certified or jurisdiction-specific carbon-accounting factors.

## Tests and build commands

Run each command from its respective project directory.

### Backend

```bash
cd backend
npm test
npm run build
```

Backend scripts:

- `npm run dev` — starts the TypeScript backend through nodemon.
- `npm test` — runs Jest.
- `npm run build` — compiles TypeScript into `dist`.
- `npm start` — runs `dist/index.js` after a successful build.

The currently checked-in backend test is a basic health/CI sanity test. It does not exercise the complete HTTP API or database flows.

### Frontend

```bash
cd frontend
npm run lint
npm run build
```

Frontend scripts:

- `npm run dev` — starts the Next.js development server.
- `npm run lint` — runs ESLint.
- `npm run build` — creates the production build.
- `npm start` — starts the production Next.js server after a successful build.

## Current limitations and implementation notes

The following points describe the current source and should be reviewed before treating AeroCarbon as a production application:

1. **Demo dashboard values:** The carbon-garden count, category percentages, community totals, streak/badge figures and some comparison values are fixed in the frontend. The dashboard API also has fallback sample values.
2. **Simulated live data:** The WebSocket server sends fixed initial figures and randomly generated emissions-saved increments. These are not measured emissions reductions.
3. **Rule-based insight:** The backend chooses a dashboard suggestion using simple thresholds on today's emissions. Despite the UI's “AI Insight” label, the current backend logic does not call an AI model.
4. **Illustrative emission factors:** Calculator factors are hardcoded approximations and are explicitly described in the UI as values to replace with authoritative factors before production.
5. **No device-specific hardware integration:** The API can receive readings from an external client, but this repository does not include device firmware, automatic discovery or a vendor-specific smart-meter connector. Some device status and power values are seeded or simulated.
6. **Frontend calls `/api/me`, but no matching backend route is present in the current `backend/src/index.ts`:** The homepage and tracking page request this endpoint to identify the signed-in user. The account-aware frontend flow is therefore incomplete until this endpoint is implemented or the frontend requests are changed.
7. **API-key middleware needs correction:** The current `requireApiKey` declaration in `backend/src/index.ts` contains a nested same-named function, while the outer middleware does not invoke it or call `next()`. Routes using this middleware (`POST /api/connect-device`, `DELETE /api/devices/:externalId` and `GET /api/readings`) may not reach their route handlers. Keep `API_KEY` unset for local development until this is corrected.
8. **CI directory names do not match the repository:** `.github/workflows/ci.yml` changes into `carbon-backend` and `carbon-frontend`, while the actual repository directories are `backend` and `frontend`. The workflow paths need to be updated for the jobs to run against this repository layout.
9. **Docker migrations are manual:** Docker Compose starts the services but does not apply Prisma migrations automatically. Run the migration command shown in the Docker section after the backend container starts.
10. **Docker frontend API URL needs validation:** Compose passes `http://backend:4000` as a public frontend environment variable. The browser generally cannot resolve the Compose-only hostname `backend`; review the browser-side API calls and proxy configuration before using this setup outside a container-to-container context.

These notes are observations about the current checked-in code, not claims about future plans. Update this README as the implementation changes.

## License

No license file is currently present in the repository. Unless a license is added, do not assume the source code is released under an open-source license.
