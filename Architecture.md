# Architecture

Aadhya follows a standard client-server architecture with a React single-page application (SPA) frontend and a NestJS REST API backend, backed by PostgreSQL.

---

## System Overview

```mermaid
graph TB
    subgraph Client["Frontend (aadhya-web)"]
        React["React 19 + TypeScript"]
        Router["React Router v7"]
        RQ["TanStack React Query"]
        Axios["Axios HTTP Client"]
    end

    subgraph Server["Backend (aadhya-server)"]
        Nest["NestJS v11"]
        Auth["JWT Auth + Passport"]
        ORM["TypeORM"]
    end

    subgraph DB["Database"]
        PG["PostgreSQL"]
    end

    React --> Router
    Router --> RQ
    RQ --> Axios
    Axios -->|REST API| Nest
    Nest --> Auth
    Nest --> ORM
    ORM --> PG

    style Client fill:#dbeafe,stroke:#3b82f6,color:#000
    style Server fill:#dcfce7,stroke:#22c55e,color:#000
    style DB fill:#fef3c7,stroke:#f59e0b,color:#000
```

---

## Frontend Architecture

The frontend is a React 19 SPA built with Vite and TypeScript.

### Layer Diagram

```mermaid
graph TB
    Pages["Pages (Routes)"] --> Components["Components"]
    Pages --> Hooks["Custom Hooks"]
    Hooks --> Services["Services (API Layer)"]
    Services --> AxiosInst["Axios Instance"]
    Components --> UI["UI Primitives (Radix)"]
    Hooks --> Contexts["React Contexts"]
    Pages --> Lib["Lib (MI Scoring, Mappings)"]

    style Pages fill:#6366f1,stroke:#4f46e5,color:#fff
    style Components fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style Hooks fill:#a78bfa,stroke:#8b5cf6,color:#fff
    style Services fill:#c4b5fd,stroke:#a78bfa,color:#000
    style UI fill:#e0e7ff,stroke:#6366f1,color:#000
    style Contexts fill:#e0e7ff,stroke:#6366f1,color:#000
    style Lib fill:#e0e7ff,stroke:#6366f1,color:#000
    style AxiosInst fill:#ddd6fe,stroke:#c4b5fd,color:#000
```

### Directory Structure

```
src/
├── pages/              # Route-level page components
│   ├── person/         # Person-facing pages (Home, Activities, Pehchan, Sajag)
│   ├── educator/       # Educator dashboard pages
│   └── common/         # Shared pages (Login, About, NotFound)
├── components/         # Reusable components
│   ├── ui/             # Primitives (Button, Card, Dialog, Input)
│   ├── blocks/         # Content blocks (ContentBlock, ActionBlock, DisplayBlock)
│   ├── sections/       # Layout sections (Header, Footer, FluidLayout)
│   ├── forms/          # Form components (LoginForm, ContactForm)
│   ├── auth/           # Route guards (ProtectedRoute, EducatorRoute)
│   └── charts/         # Data visualization (Radar, Bar, Pie, Line charts)
├── services/           # API service layer (auth, assessments, activities, educator)
├── hooks/              # Custom React hooks (useKeyboardNavigation, useActivities)
├── contexts/           # React context providers (Theme, Navigation)
├── lib/                # Utilities (MI scoring, skill mapping, NSQF alignment)
├── types/              # TypeScript type definitions
├── schemas/            # Zod validation schemas
├── i18n/               # Internationalization (4 languages)
├── constants/          # Navigation items, slide data
└── data/               # MI assessment questions (64 questions, 8 domains)
```

### Routing

Routes are defined in `src/router/AppRouter.tsx` with three protection levels:

| Route Pattern | Protection | Purpose |
|---------------|-----------|---------|
| `/login` | Public | Authentication |
| `/presentation` | Public | Slideshow presentation |
| `/home` | ProtectedRoute | Person's assessment dashboard |
| `/assessment/:id/*` | ProtectedRoute | Assessment flow (start, activity, thank-you) |
| `/pehachan` | ProtectedRoute | MI results - Self Recognition |
| `/sajag` | ProtectedRoute | Vocational guidance |
| `/dashboard/*` | EducatorRoute | Educator management panel |

### State Management

Aadhya uses a layered state management approach — no single global store:

| Layer | Tool | Purpose |
|-------|------|---------|
| Server state | TanStack React Query | API data caching, fetching, synchronization |
| Form state | React Hook Form + Zod | Form values, validation, submission |
| UI state | React Context | Theme (light/dark), navigation state |
| Local state | React useState/useReducer | Component-specific transient state |

---

## Backend Architecture

The backend is a NestJS v11 application following the modular architecture pattern.

### Module Structure

```mermaid
graph TB
    App["AppModule"] --> AuthMod["AuthModule"]
    App --> PersonMod["PersonModule"]
    App --> ActMod["ActivitiesModule"]
    App --> AssMod["AssessmentsModule"]
    App --> ResMod["ResponsesModule"]

    AuthMod --> JWT["JWT Strategy"]
    AuthMod --> Passport["Passport"]

    PersonMod --> PersonEntity["Person Entity"]
    ActMod --> ActivityEntity["Activity Entity"]
    AssMod --> AssessmentEntity["Assessment Entity"]
    ResMod --> ResponseEntity["Response Entity"]

    PersonEntity --> PG["PostgreSQL"]
    ActivityEntity --> PG
    AssessmentEntity --> PG
    ResponseEntity --> PG

    style App fill:#22c55e,stroke:#16a34a,color:#fff
    style PG fill:#fef3c7,stroke:#f59e0b,color:#000
```

### Request Lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Global Guard
    participant Ctrl as Controller
    participant Svc as Service
    participant DB as PostgreSQL

    C->>G: HTTP Request + JWT
    G->>G: Validate JWT Token
    G->>G: Check Role (if @Roles)
    G->>Ctrl: Authenticated Request
    Ctrl->>Ctrl: Validate DTO
    Ctrl->>Svc: Business Logic
    Svc->>DB: TypeORM Query
    DB-->>Svc: Result
    Svc-->>Ctrl: Processed Data
    Ctrl-->>C: JSON Response
```

### Global Middleware

| Middleware | Purpose |
|-----------|---------|
| `JwtAuthGuard` | Authenticates all requests (except `@Public()` routes) |
| `RolesGuard` | Enforces role-based access on `@Roles()` decorated endpoints |
| `ResponseInterceptor` | Wraps all responses in a consistent format |
| `GlobalExceptionFilter` | Catches and formats all errors consistently |

---

## Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant BE as Backend
    participant DB as Database

    U->>FE: Enter credentials
    FE->>BE: POST /api/v1/auth/login
    BE->>DB: Verify credentials (bcrypt)
    DB-->>BE: User record
    BE-->>FE: JWT token + user data
    FE->>FE: Store in localStorage

    Note over FE,BE: Subsequent requests

    FE->>BE: Request + Authorization: Bearer {token}
    BE->>BE: JwtAuthGuard validates token
    BE-->>FE: Protected resource
```

---

## Data Flow: Assessment Lifecycle

```mermaid
graph TB
    Start["Person opens assessment"] --> Load["Load activities from API"]
    Load --> Question["Display question with 5-point scale"]
    Question --> Answer["Person selects answer"]
    Answer --> Save["POST /responses/submit-answer"]
    Save --> Next{More questions?}
    Next -->|Yes| Question
    Next -->|No| Complete["Assessment complete"]
    Complete --> Scores["GET /activities/intelligences"]
    Scores --> Pehchan["Pehchan: Radar chart + top 3 intelligences"]
    Pehchan --> Skills["Map to skills + teaching styles"]

    style Start fill:#6366f1,stroke:#4f46e5,color:#fff
    style Complete fill:#22c55e,stroke:#16a34a,color:#fff
    style Pehchan fill:#8b5cf6,stroke:#7c3aed,color:#fff
```

---

## Deployment Architecture

```mermaid
graph LR
    Browser["Browser"] -->|HTTPS| Nginx["Nginx"]
    Nginx -->|Static files| Dist["dist/ (Vite build)"]
    Nginx -->|/api/*| NestJS["NestJS Server :3001"]
    NestJS --> PG["PostgreSQL :5433"]

    style Browser fill:#e0e7ff,stroke:#6366f1,color:#000
    style Nginx fill:#dbeafe,stroke:#3b82f6,color:#000
    style Dist fill:#dcfce7,stroke:#22c55e,color:#000
    style NestJS fill:#dcfce7,stroke:#22c55e,color:#000
    style PG fill:#fef3c7,stroke:#f59e0b,color:#000
```

Both frontend and backend are containerized with Docker. See [[Deployment]] for details.
