# Data Model

Aadhya uses PostgreSQL with TypeORM. All entities support soft deletion (`deletedAt` timestamp) and automatic timestamp tracking (`createdAt`, `updatedAt`).

---

## Entity Relationship Diagram

```mermaid
erDiagram
    Person ||--o| Intelligence : has
    Person ||--o| Personality : has
    Person ||--o| Physical : has
    Person ||--o| Financial : has
    Person ||--o{ Relationships : has
    Person ||--o{ Response : submits
    Assessment ||--o{ Activity : contains
    Activity ||--o{ Response : receives

    Person {
        uuid id PK
        string name
        int yob
        string username
        string password
        string role
        string email
        timestamp createdAt
        timestamp updatedAt
        timestamp deletedAt
    }

    Intelligence {
        uuid id PK
        uuid personId FK
        jsonb data
    }

    Personality {
        uuid id PK
        uuid personId FK
        jsonb data
    }

    Physical {
        uuid id PK
        uuid personId FK
        jsonb data
    }

    Financial {
        uuid id PK
        uuid personId FK
        jsonb data
    }

    Relationships {
        uuid id PK
        uuid personId FK
        uuid relatedPersonId FK
        string relationType
        jsonb data
    }

    Assessment {
        uuid id PK
        string name
        string description
        string introduction
        string conclusion
        timestamp createdAt
        timestamp updatedAt
        timestamp deletedAt
    }

    Activity {
        uuid id PK
        uuid assessmentId FK
        string type
        string domain
        string attribute
        jsonb metadata
        timestamp createdAt
        timestamp updatedAt
        timestamp deletedAt
    }

    Response {
        uuid id PK
        uuid personId FK
        uuid activityId FK
        string domain
        string attribute
        jsonb responseData
        float previousScore
        float newScore
        float scoreChange
        int timeSpentSeconds
        jsonb metadata
        timestamp createdAt
        timestamp updatedAt
        timestamp deletedAt
    }
```

---

## Core Entities

### Person

The central entity representing any individual in the system — children being assessed and educators managing them. Named "Person" rather than "Child" because the platform serves individuals of all ages.

| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `name` | string | Display name |
| `yob` | integer | Year of birth |
| `username` | string | Login username |
| `password` | string | Hashed password (bcrypt) |
| `role` | string | `person` or `educator` |
| `email` | string | Optional email |

**Relationships:**
- One-to-one: Intelligence, Personality, Physical, Financial
- One-to-many: Relationships, Responses

### Assessment

A structured collection of activities (questions) that form a complete assessment.

| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `name` | string | Assessment title |
| `description` | string | Brief description |
| `introduction` | string | Text shown before starting |
| `conclusion` | string | Text shown after completing |

**Relationships:**
- One-to-many: Activities

### Activity

A single question or task within an assessment. Maps to a specific MI domain.

| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `assessmentId` | UUID | Parent assessment |
| `type` | string | Activity type |
| `domain` | string | MI domain (e.g., `LINGUISTIC`, `SPATIAL`) |
| `attribute` | string | Sub-domain attribute |
| `metadata` | JSONB | Flexible data — question text, options, etc. |

**Metadata structure:**
```json
{
  "question": "I enjoy reading books and stories",
  "options": [
    { "value": 1, "label": "Completely agree" },
    { "value": 2, "label": "Somewhat agree" },
    { "value": 3, "label": "Unsure" },
    { "value": 4, "label": "Somewhat disagree" },
    { "value": 5, "label": "Completely disagree" }
  ]
}
```

### Response

A person's answer to an activity, including score tracking.

| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Primary key |
| `personId` | UUID | Person who responded |
| `activityId` | UUID | Activity answered |
| `domain` | string | MI domain |
| `attribute` | string | Sub-domain attribute |
| `responseData` | JSONB | Answer value and metadata |
| `previousScore` | float | Score before this response |
| `newScore` | float | Score after this response |
| `scoreChange` | float | Delta (new - previous) |
| `timeSpentSeconds` | integer | Time spent on this question |
| `metadata` | JSONB | Additional tracking data |

---

## Profile Entities

These entities store different dimensions of a person's profile. All use JSONB for flexible, evolving data structures.

### Intelligence

Stores computed MI scores for a person.

```json
{
  "LINGUISTIC": 72,
  "LOGICAL_MATHEMATICAL": 65,
  "SPATIAL": 80,
  "BODILY_KINESTHETIC": 55,
  "MUSICAL": 45,
  "INTERPERSONAL": 60,
  "INTRAPERSONAL": 78,
  "NATURALISTIC": 50
}
```

### Personality, Physical, Financial

Planned for Phase 2 — additional attribute dimensions beyond MI. Currently defined as entities with JSONB `data` fields, ready for future expansion.

---

## Relationships Entity

Tracks relationships between persons (e.g., educator-child assignments).

| Field | Type | Description |
|-------|------|-------------|
| `personId` | UUID | First person |
| `relatedPersonId` | UUID | Related person |
| `relationType` | string | Type of relationship |
| `data` | JSONB | Additional relationship metadata |

---

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| **JSONB for flexible data** | Allows schema evolution without migrations for metadata, scores, and profile data |
| **Soft deletes** | Data retention and audit trail — records are never permanently deleted |
| **UUID primary keys** | No sequential IDs exposed, supports distributed systems |
| **"Person" not "Child"** | The platform serves individuals of all ages, including adults with disabilities |
| **Separate profile entities** | Intelligence, Personality, Physical, Financial are distinct dimensions that evolve independently |
