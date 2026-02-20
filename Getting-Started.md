# Getting Started

This guide covers setting up both the frontend (aadhya-web) and backend (aadhya-server) for local development.

---

## Prerequisites

| Tool | Version | Required For |
|------|---------|-------------|
| **Node.js** | 18+ | Both frontend and backend |
| **npm** or **pnpm** | Latest | Package management |
| **PostgreSQL** | 14+ | Backend database |
| **Docker** (optional) | Latest | Containerized development |
| **Git** | Latest | Source control |

---

## Quick Start

```mermaid
graph LR
    Clone["Clone repos"] --> Backend["Setup backend"]
    Backend --> DB["Setup database"]
    DB --> Frontend["Setup frontend"]
    Frontend --> Dev["Start developing"]

    style Clone fill:#e0e7ff,stroke:#6366f1,color:#000
    style Dev fill:#22c55e,stroke:#16a34a,color:#fff
```

---

## Backend Setup (aadhya-server)

### 1. Clone and install

```bash
git clone https://github.com/urf/aadhya-server.git
cd aadhya-server
pnpm install
```

### 2. Configure environment

Copy the environment template and configure:

```bash
cp .env.template .env
```

Edit `.env` with your local settings:

```env
DB_HOST=localhost
DB_PORT=5433
DB_USERNAME=postgres
DB_PASSWORD=your_password
DB_NAME=aadhya
JWT_SECRET=your-secret-key-change-in-production
PORT=3001
```

### 3. Setup PostgreSQL

Create the database:

```bash
createdb aadhya
```

Or with Docker:

```bash
docker run -d \
  --name aadhya-postgres \
  -e POSTGRES_DB=aadhya \
  -e POSTGRES_PASSWORD=your_password \
  -p 5433:5432 \
  postgres:14
```

### 4. Run migrations

```bash
pnpm run migration:run
```

### 5. Start the server

```bash
pnpm run start:dev
```

The API will be available at `http://localhost:3001/api/v1`.

Verify with: `GET http://localhost:3001/health`

---

## Frontend Setup (aadhya-web)

### 1. Clone and install

```bash
git clone https://github.com/urf/aadhya-web.git
cd aadhya-web
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env`:

```env
VITE_API_BASE_URL=http://localhost:3001/api
VITE_APP_NAME=Aadhya Web
VITE_APP_VERSION=1.0.0
VITE_ENVIRONMENT=development
```

### 3. Start development server

```bash
npm run dev
```

The app will be available at `http://localhost:3000`.

---

## Docker Setup (Alternative)

If you prefer Docker for the full stack:

### Frontend only

```bash
cd aadhya-web
docker-compose up
```

### Backend with Docker Compose

```bash
cd aadhya-server
docker-compose up
```

This starts both the NestJS server and PostgreSQL.

---

## Available Scripts

### Frontend (aadhya-web)

| Script | Command | Description |
|--------|---------|-------------|
| Dev server | `npm run dev` | Start Vite dev server with HMR |
| Build | `npm run build` | TypeScript compile + Vite production build |
| Preview | `npm run preview` | Preview production build locally |
| Type check | `npm run type-check` | Run TypeScript type checking |
| Lint | `npm run lint:check` | Check code with ESLint |
| Lint fix | `npm run lint:fix` | Auto-fix ESLint issues |
| Format | `npm run prettier:check` | Check code formatting |
| Format fix | `npm run prettier:fix` | Auto-format code |
| Test | `npm test` | Run Vitest test suite |
| Test UI | `npm run test:ui` | Run tests with Vitest UI |
| Coverage | `npm run test:coverage` | Generate test coverage report |

### Backend (aadhya-server)

| Script | Command | Description |
|--------|---------|-------------|
| Dev server | `pnpm run start:dev` | Start NestJS in watch mode |
| Build | `pnpm run build` | Compile TypeScript |
| Production | `pnpm run start:prod` | Start compiled production server |
| Migrations | `pnpm run migration:run` | Run database migrations |

---

## Verifying the Setup

Once both servers are running:

1. Open `http://localhost:3000` — you should see the login page
2. Check `http://localhost:3001/health` — should return a health status
3. Check `http://localhost:3001/db-check` — should confirm database connection

### Test Login

After running migrations, a seeded test user should be available. Check the migration files for seeded credentials, or register a new account via the API:

```bash
curl -X POST http://localhost:3001/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "testuser", "password": "password123", "name": "Test User", "yob": 2010}'
```

---

## Project Structure Overview

```
aadhya/
├── aadhya-web/          # React frontend
│   ├── src/             # Application source
│   ├── public/          # Static assets
│   ├── dist/            # Production build output
│   └── package.json
├── aadhya-server/       # NestJS backend
│   ├── src/             # Application source
│   │   ├── auth/        # Authentication module
│   │   ├── person/      # Person management
│   │   ├── activities/  # Activities/questions
│   │   ├── assessments/ # Assessment management
│   │   ├── responses/   # Response tracking
│   │   └── entities/    # Database entities
│   └── package.json
└── aadhya-web.wiki/     # This wiki
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Port 3000 in use | Change in `vite.config.ts` or kill the process |
| Port 3001 in use | Change `PORT` in backend `.env` |
| Database connection refused | Verify PostgreSQL is running and port matches `.env` |
| CORS errors | Backend allows frontend origin by default in dev |
| JWT errors | Ensure `JWT_SECRET` matches between frontend requests and backend |
| Missing migrations | Run `pnpm run migration:run` in the backend |
