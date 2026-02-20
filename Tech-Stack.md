# Tech Stack

Aadhya is a full-stack TypeScript application with a React frontend and NestJS backend.

---

## Overview

```mermaid
graph TB
    subgraph Frontend["aadhya-web"]
        React["React 19"]
        TS1["TypeScript 5.9"]
        Vite["Vite 5"]
        Tailwind["Tailwind CSS v4"]
        Radix["Radix UI"]
        RQ["TanStack React Query"]
        RHF["React Hook Form"]
        Zod1["Zod"]
        Router["React Router v7"]
        Recharts["Recharts"]
        i18n["i18next"]
        Axios["Axios"]
    end

    subgraph Backend["aadhya-server"]
        Nest["NestJS v11"]
        TS2["TypeScript"]
        TypeORM["TypeORM"]
        Passport["Passport + JWT"]
        ClassVal["class-validator"]
        Bcrypt["bcrypt"]
    end

    subgraph Infra["Infrastructure"]
        PG["PostgreSQL"]
        Docker["Docker"]
        Nginx["Nginx"]
    end

    Axios -->|REST API| Nest
    TypeORM --> PG
    Docker --> Frontend
    Docker --> Backend
    Nginx --> Frontend

    style Frontend fill:#dbeafe,stroke:#3b82f6,color:#000
    style Backend fill:#dcfce7,stroke:#22c55e,color:#000
    style Infra fill:#fef3c7,stroke:#f59e0b,color:#000
```

---

## Frontend (aadhya-web)

### Core

| Technology | Version | Purpose |
|-----------|---------|---------|
| **React** | 19.0.0 | UI component library |
| **TypeScript** | 5.9 | Type-safe JavaScript |
| **Vite** | 5.0.8 | Build tool and dev server |
| **React Router** | 7.6.3 | Client-side routing |

### UI & Styling

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Tailwind CSS** | 4.1.11 | Utility-first CSS framework |
| **Radix UI** | Various | Accessible headless component primitives |
| **Lucide React** | 0.525.0 | Icon library |
| **class-variance-authority** | 0.7.1 | Component variant management |
| **clsx** + **tailwind-merge** | Latest | Conditional class composition |

### Data & State

| Technology | Version | Purpose |
|-----------|---------|---------|
| **TanStack React Query** | 5.81.5 | Server state management and caching |
| **React Hook Form** | 7.60.0 | Form state management |
| **Zod** | 3.25.74 | Schema validation (forms and data) |
| **Axios** | 1.13.2 | HTTP client with interceptors |

### Visualization & Content

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Recharts** | 3.0.2 | React charting (Radar, Bar, Pie, Line) |
| **Mermaid** | 11.4.1 | Diagram rendering in presentations |
| **Fuse.js** | 7.1.0 | Client-side fuzzy search |

### Internationalization

| Technology | Version | Purpose |
|-----------|---------|---------|
| **i18next** | 25.3.1 | Translation framework |
| **react-i18next** | 15.6.0 | React bindings for i18next |
| **i18next-browser-languagedetector** | 8.2.0 | Auto-detect browser language |

### Utilities

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Day.js** | 1.11.13 | Lightweight date manipulation |
| **usehooks-ts** | 3.1.1 | TypeScript React hook collection |
| **react-resizable-panels** | 4.6.4 | Resizable panel layouts |

### Dev Tools

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Vitest** | 3.2.4 | Unit testing framework |
| **Testing Library** | 16.3.0 | React component testing |
| **ESLint** | 8.55.0 | Code linting |
| **Prettier** | 3.6.2 | Code formatting |

---

## Backend (aadhya-server)

### Core

| Technology | Version | Purpose |
|-----------|---------|---------|
| **NestJS** | 11.0.1 | Node.js server framework |
| **TypeScript** | Latest | Type-safe JavaScript |
| **Express** | Via NestJS | HTTP server platform |

### Database & ORM

| Technology | Version | Purpose |
|-----------|---------|---------|
| **PostgreSQL** | Latest | Relational database |
| **TypeORM** | 0.3.25 | Object-relational mapping |
| **pg** | Latest | PostgreSQL Node.js driver |

### Authentication & Security

| Technology | Version | Purpose |
|-----------|---------|---------|
| **@nestjs/jwt** | Latest | JWT token generation and validation |
| **@nestjs/passport** | Latest | Authentication middleware |
| **passport-jwt** | Latest | JWT strategy for Passport |
| **bcrypt** | Latest | Password hashing (10 salt rounds) |

### Validation

| Technology | Version | Purpose |
|-----------|---------|---------|
| **class-validator** | Latest | DTO validation with decorators |
| **class-transformer** | Latest | Object transformation |

### Configuration

| Technology | Version | Purpose |
|-----------|---------|---------|
| **@nestjs/config** | Latest | Environment configuration |
| **Doppler** | External | Secure secrets management |

---

## Infrastructure

| Technology | Purpose |
|-----------|---------|
| **Docker** | Containerization (dev and production images) |
| **Docker Compose** | Multi-container orchestration |
| **Nginx** | Production static file serving and SPA routing |

---

## Why These Choices?

| Decision | Rationale |
|----------|-----------|
| **React 19** | Latest features, strong ecosystem, large contributor base for FOSS |
| **TypeScript everywhere** | Full-stack type safety, better developer experience, fewer runtime bugs |
| **Tailwind CSS v4** | Rapid UI development, consistent design tokens, small bundle |
| **Radix UI** | Accessibility built-in — critical for a disability-focused platform |
| **TanStack Query** | Eliminates manual loading/error/caching logic for API calls |
| **Zod** | Runtime validation that mirrors TypeScript types |
| **NestJS** | Structured, testable, enterprise-grade Node.js framework |
| **PostgreSQL** | Robust, JSONB support for flexible schema evolution |
| **Vite** | Fast builds and HMR for productive development |
