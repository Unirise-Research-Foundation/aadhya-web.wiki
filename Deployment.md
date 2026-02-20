# Deployment

Aadhya supports multiple deployment strategies — from Docker containers to manual builds served by Nginx.

---

## Architecture

```mermaid
graph TB
    subgraph Production["Production Deployment"]
        Nginx["Nginx :80"]
        NestJS["NestJS :3001"]
        PG["PostgreSQL :5433"]
    end

    Browser["Browser"] -->|HTTPS| Nginx
    Nginx -->|Static files| Dist["dist/ (SPA)"]
    Nginx -->|/api proxy| NestJS
    NestJS --> PG

    style Production fill:#dcfce7,stroke:#22c55e,color:#000
    style Browser fill:#e0e7ff,stroke:#6366f1,color:#000
```

---

## Docker Deployment (Recommended)

### Production Build — Frontend

The production Dockerfile uses a multi-stage build:

1. **Stage 1 (Build):** Node.js compiles TypeScript and bundles with Vite
2. **Stage 2 (Serve):** Nginx serves the static `dist/` output

```bash
cd aadhya-web

# Build production image
docker build -t aadhya-web-prod .

# Run container
docker run -p 80:80 aadhya-web-prod
```

### Development Build — Frontend

```bash
cd aadhya-web

# Build dev image
docker build -f Dockerfile.dev -t aadhya-web-dev .

# Run with volume mount for live reloading
docker run -p 3000:3000 -v $(pwd):/app -v /app/node_modules aadhya-web-dev
```

### Docker Compose

For multi-container orchestration:

```bash
# Development
docker-compose up

# Production
docker-compose --profile prod up
```

---

## Manual Deployment

### Frontend

```bash
cd aadhya-web

# Install dependencies
npm install

# Build for production
npm run build

# Output in dist/ — serve with any static file server
```

The `dist/` directory contains the complete SPA. Serve it with Nginx, Apache, Caddy, or any static file server.

### Backend

```bash
cd aadhya-server

# Install dependencies
pnpm install

# Build
pnpm run build

# Run production server
pnpm run start:prod
```

---

## Nginx Configuration

The included `nginx.conf` handles SPA routing (all paths fall through to `index.html`):

Key settings:
- Serves static files from `/usr/share/nginx/html`
- `try_files $uri $uri/ /index.html` — SPA catch-all routing
- Gzip compression enabled
- Cache headers for static assets

For API proxying, add to your Nginx config:

```nginx
location /api {
    proxy_pass http://localhost:3001;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
}
```

---

## Environment Variables

### Frontend (aadhya-web)

| Variable | Default | Description |
|----------|---------|-------------|
| `VITE_API_BASE_URL` | `http://localhost:3001/api` | Backend API base URL |
| `VITE_APP_NAME` | `Aadhya Web` | Application display name |
| `VITE_APP_VERSION` | `1.0.0` | Application version |
| `VITE_ENVIRONMENT` | `development` | Environment identifier |
| `VITE_ENABLE_ANALYTICS` | `false` | Enable analytics (optional) |
| `VITE_ENABLE_DEBUG` | `false` | Enable debug mode (optional) |

> Note: All frontend env vars must be prefixed with `VITE_` to be exposed to the client bundle.

### Backend (aadhya-server)

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3001` | Server port |
| `DB_HOST` | `localhost` | PostgreSQL host |
| `DB_PORT` | `5433` | PostgreSQL port |
| `DB_USERNAME` | `postgres` | Database user |
| `DB_PASSWORD` | — | Database password |
| `DB_NAME` | `aadhya` | Database name |
| `JWT_SECRET` | — | JWT signing secret (change in production!) |

### Secrets Management

The backend supports [Doppler](https://www.doppler.com/) for secure environment variable management in production. See the backend's `local-setup.README.md` for Doppler configuration.

---

## Database Migrations

Before starting the backend in a new environment:

```bash
cd aadhya-server
pnpm run migration:run
```

This applies all pending migrations, including:
- Schema creation (persons, assessments, activities, responses)
- Seeded test data
- MI assessment questions (64 questions across 8 domains)

---

## Health Checks

Verify deployment with these endpoints:

| Endpoint | Expected | Description |
|----------|----------|-------------|
| `GET /` | 200 | Server is running |
| `GET /health` | 200 | Health check |
| `GET /db-check` | 200 | Database connection OK |

---

## Deployment Checklist

- [ ] Set `JWT_SECRET` to a strong, unique value
- [ ] Configure `DB_PASSWORD` securely
- [ ] Set `VITE_API_BASE_URL` to the production API URL
- [ ] Run database migrations
- [ ] Verify health endpoints
- [ ] Enable HTTPS via reverse proxy or load balancer
- [ ] Configure CORS for production domains
- [ ] Set `VITE_ENVIRONMENT=production`
