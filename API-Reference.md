# API Reference

Aadhya's REST API is served by the NestJS backend at `/api/v1`. All endpoints return JSON.

**Base URL:** `http://localhost:3001/api/v1` (development)

---

## Authentication

All endpoints require JWT authentication unless marked as **Public**.

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response format:**
```json
{
  "data": { ... },
  "message": "Optional message"
}
```

---

## Auth

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/auth/register` | Public | Register a new user |
| `POST` | `/auth/login` | Public | Login and receive JWT |

### POST `/auth/register`

**Request:**
```json
{
  "username": "string",
  "password": "string",
  "name": "string",
  "yob": 2010
}
```

**Response:**
```json
{
  "data": {
    "access_token": "jwt_token_here",
    "user": {
      "id": "uuid",
      "username": "string",
      "name": "string",
      "role": "person"
    }
  }
}
```

### POST `/auth/login`

**Request:**
```json
{
  "username": "string",
  "password": "string"
}
```

**Response:** Same as register.

---

## Persons

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/persons` | JWT | List all persons (paginated) |
| `GET` | `/persons/:personId` | JWT | Get person by ID |
| `POST` | `/persons` | JWT | Create a person |
| `PUT` | `/persons/:personId` | JWT | Update a person |
| `DELETE` | `/persons/:personId` | JWT | Soft-delete a person |
| `GET` | `/persons/my-children` | JWT + Educator | Get educator's assigned children |
| `POST` | `/persons/add-child` | JWT + Educator | Add a child under this educator |

### POST `/persons/add-child`

**Request:**
```json
{
  "name": "string",
  "yob": 2012
}
```

---

## Assessments

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/assessments` | JWT | List all assessments |
| `GET` | `/assessments/:id` | JWT | Get assessment by ID |
| `POST` | `/assessments` | JWT | Create an assessment |
| `PATCH` | `/assessments/:id` | JWT | Update an assessment |
| `DELETE` | `/assessments/:id` | JWT | Delete an assessment |

### GET `/assessments`

**Response:**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Multiple Intelligences Assessment",
      "description": "Based on Howard Gardner's Theory",
      "introduction": "Welcome text...",
      "conclusion": "Thank you text...",
      "activities": [...],
      "createdAt": "2025-01-01T00:00:00Z",
      "updatedAt": "2025-01-01T00:00:00Z"
    }
  ]
}
```

---

## Activities

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/activities?limit=N&page=N` | JWT | Get random activities (paginated) |
| `GET` | `/activities/entity?assessmentId=X` | JWT | Get activities for an assessment |
| `GET` | `/activities/entity/:id` | JWT | Get single activity |
| `POST` | `/activities/entity` | JWT | Create an activity |
| `PATCH` | `/activities/entity/:id` | JWT | Update an activity |
| `DELETE` | `/activities/entity/:id` | JWT | Delete an activity |
| `GET` | `/activities/intelligences` | JWT | Get current user's MI scores |
| `GET` | `/activities/intelligences/:personId` | JWT | Get a person's MI scores |

### GET `/activities/intelligences`

**Response:**
```json
{
  "data": {
    "LINGUISTIC": 72,
    "LOGICAL_MATHEMATICAL": 65,
    "SPATIAL": 80,
    "BODILY_KINESTHETIC": 55,
    "MUSICAL": 45,
    "INTERPERSONAL": 60,
    "INTRAPERSONAL": 78,
    "NATURALISTIC": 50
  }
}
```

---

## Responses

All response endpoints require JWT authentication.

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/responses` | JWT | Create a response |
| `POST` | `/responses/submit-answer` | JWT | Submit an activity answer |
| `GET` | `/responses` | JWT | Get responses (filterable) |
| `GET` | `/responses/my-responses` | JWT | Get current user's responses |
| `GET` | `/responses/my-stats` | JWT | Get current user's stats |
| `GET` | `/responses/:id` | JWT | Get single response |
| `GET` | `/responses/person/:personId` | JWT | Get all responses for a person |
| `GET` | `/responses/activity/:activityId` | JWT | Get all responses for an activity |
| `GET` | `/responses/person/:personId/stats` | JWT | Get stats for a person |

### POST `/responses/submit-answer`

**Request:**
```json
{
  "activityId": "uuid",
  "optionValue": 3
}
```

**Response:**
```json
{
  "data": {
    "id": "uuid",
    "personId": "uuid",
    "activityId": "uuid",
    "domain": "LINGUISTIC",
    "responseData": { "value": 3 },
    "previousScore": 50,
    "newScore": 50,
    "scoreChange": 0
  }
}
```

---

## Health & Status

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/` | Public | Server status |
| `GET` | `/health` | Public | Health check |
| `GET` | `/db-check` | Public | Database connection check |

---

## Error Responses

Errors follow a consistent format:

```json
{
  "statusCode": 401,
  "message": "Unauthorized",
  "error": "Unauthorized"
}
```

| Status | Meaning |
|--------|---------|
| `400` | Bad request — validation failed |
| `401` | Unauthorized — invalid or missing JWT |
| `403` | Forbidden — insufficient role |
| `404` | Not found |
| `500` | Internal server error |

---

## Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant API

    Client->>API: POST /auth/login {username, password}
    API-->>Client: {access_token, user}

    Note over Client: Store token in localStorage

    Client->>API: GET /assessments (Authorization: Bearer token)
    API-->>Client: {data: [...]}

    Note over Client,API: Token expires after 24 hours

    Client->>API: Any request with expired token
    API-->>Client: 401 Unauthorized
    Note over Client: Clear storage, redirect to /login
```
