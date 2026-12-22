# MIND API Reference

**Document Version:** 1.1  
**Last Updated:** December 2026  
**Base URL:** `http://<frontend-load-balancer>/api` (through Nginx) or `http://localhost:8080/api` (local backend)

> This reference is written from the backend source (`backend/cmd/main.go`, `backend/internal/handlers`, `backend/internal/models`). There is no API versioning, rate limiting, search endpoint or client SDK.

---

## Table of Contents

1. [API Overview](#api-overview)
2. [Authentication](#authentication)
3. [Error Handling](#error-handling)
4. [Authentication Endpoints](#authentication-endpoints)
5. [Notes Endpoints](#notes-endpoints)
6. [Health Check Endpoints](#health-check-endpoints)
7. [Complete Example](#complete-example)
8. [Limitations](#limitations)

---

## API Overview

- **Protocol:** HTTP (no TLS in the deployed setup)
- **Data Format:** JSON
- **Style:** REST-like, Gin router
- **Authentication:** JWT Bearer token

### Endpoints

| Method | Path | Auth | Handler |
|--------|------|------|---------|
| GET | `/health` | No | inline in `main.go` |
| GET | `/api/health` | No | inline in `main.go` |
| POST | `/api/auth/signup` | No | `Signup` |
| POST | `/api/auth/login` | No | `Login` |
| GET | `/api/profile` | Yes | `GetProfile` |
| GET | `/api/notes` | Yes | `GetNotes` |
| POST | `/api/notes` | Yes | `CreateNote` |
| GET | `/api/notes/:id` | Yes | `GetNote` |
| PUT | `/api/notes/:id` | Yes | `UpdateNote` |
| DELETE | `/api/notes/:id` | Yes | `DeleteNote` |
| PATCH | `/api/notes/:id/star` | Yes | `ToggleStarNote` |

### CORS

The backend only allows the origin `http://localhost:3000` (local Vite dev server). In the cluster the browser calls the API on the same origin through Nginx, so CORS does not apply.

---

## Authentication

### Flow

1. `POST /api/auth/signup` or `POST /api/auth/login` returns a `token`
2. The frontend stores it in `localStorage`
3. Every protected request sends `Authorization: Bearer <token>`

### Token

- HS256, signed with the `JWT_SECRET` environment variable
- Claims: `user_id`, `email`, `iat`, `exp`
- Valid for **7 days**; there is no refresh endpoint and no server-side logout

### Middleware Behaviour

`AuthMiddleware` rejects the request with `401` when:

| Condition | `error` message |
|-----------|-----------------|
| No `Authorization` header | `Authorization header required` |
| Header does not start with `Bearer ` | `Invalid authorization header format` |
| Bad signature, wrong algorithm or expired | `Invalid or expired token` |
| `user_id` claim missing | `Invalid token claims` |
| User no longer exists | `User not found` |

---

## Error Handling

All errors are returned as:

```json
{ "error": "message" }
```

| Status | Used for |
|--------|----------|
| 200 | Success |
| 201 | Created (signup, create note) |
| 400 | Invalid JSON or failed validation (the message is Gin's validator error text) |
| 401 | Authentication failures, wrong email/password |
| 404 | Note not found, or it belongs to another user |
| 409 | Email already exists (signup) |
| 500 | Database errors, token generation failure |

---

## Authentication Endpoints

### Sign Up

`POST /api/auth/signup`

**Body:**

| Field | Type | Rules |
|-------|------|-------|
| `email` | string | required, valid email |
| `password` | string | required, at least 6 characters |

```bash
curl -X POST http://localhost:8080/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"secret123"}'
```

**201 Created:**

```json
{
  "token": "<jwt>",
  "user": {
    "id": 2,
    "email": "user@example.com",
    "created_at": "<timestamp>",
    "updated_at": "<timestamp>",
    "notes": null
  }
}
```

**Errors:** `400` (validation), `409` `Email already exists`, `500`.

### Log In

`POST /api/auth/login`

Same body and response shape as sign up, with status `200`.

**Errors:** `400` (validation), `401` `Invalid credentials` (unknown email or wrong password), `500`.

A demo account is seeded at startup: `demo@example.com` / `demo123456`.

### Current User

`GET /api/profile` (auth required)

**200 OK:**

```json
{ "user": { "id": 1, "email": "demo@example.com", "created_at": "<timestamp>", "updated_at": "<timestamp>", "notes": null } }
```

---

## Notes Endpoints

All notes endpoints require authentication and only operate on the caller's own notes.

### Note Object

| Field | Type | Notes |
|-------|------|-------|
| `id` | number | |
| `user_id` | number | owner |
| `title` | string | required on create |
| `content` | string | |
| `color` | string | free text; the UI uses `customyellow`, `customred`, `customgreen`, `customblue`, `custompurple` |
| `status` | string | free text, default `note`; the UI uses `note`, `todo:inprogress`, `todo:done`, `todo:nostatus` |
| `starred` | boolean | default `false` |
| `created_at`, `updated_at` | string | RFC 3339 timestamps |

Successful notes responses wrap the result in `data`.

### List Notes

`GET /api/notes`

Returns every (non-deleted) note of the user. No pagination, sorting or filtering parameters.

```json
{ "data": [ { "id": 1, "user_id": 1, "title": "My note", "content": "...", "color": "customblue", "starred": false, "status": "note", "created_at": "<timestamp>", "updated_at": "<timestamp>" } ] }
```

### Get Note

`GET /api/notes/:id` → `200 {"data": note}` or `404 {"error": "Note not found"}`.

### Create Note

`POST /api/notes`

```bash
curl -X POST http://localhost:8080/api/notes \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"First note","content":"Hello","color":"customblue","status":"todo:inprogress"}'
```

Only `title` is required. If `status` is empty it becomes `note`.

**201 Created:** `{"data": note}`. **Errors:** `400` (missing title / bad JSON), `500`.

### Update Note

`PUT /api/notes/:id`

Body fields (all optional): `title`, `content`, `color`, `status`, `starred` (boolean).

Only non-empty strings are applied, so a field cannot be cleared by sending `""`. `starred` is applied whenever it is present.

**200 OK:** `{"data": note}`. **Errors:** `400`, `404`, `500`.

### Delete Note

`DELETE /api/notes/:id`

Soft delete (GORM sets `deleted_at`; the note no longer appears in any response).

**200 OK:**

```json
{ "message": "Note deleted successfully" }
```

**Errors:** `404`, `500`.

### Toggle Star

`PATCH /api/notes/:id/star` (no body)

Flips `starred` and returns `200 {"data": note}`. **Errors:** `404`, `500`.

---

## Health Check Endpoints

`GET /health` and `GET /api/health` (no auth):

```json
{ "message": "Notes API is running", "status": "ok" }
```

They do not check the database. There are no readiness/liveness probes using them in the Kubernetes manifests.

---

## Complete Example

```bash
API=http://localhost:8080/api

# Log in with the demo account
TOKEN=$(curl -s -X POST $API/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"demo@example.com","password":"demo123456"}' | jq -r .token)

# Create a note
ID=$(curl -s -X POST $API/notes \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"title":"Shopping","content":"milk, eggs"}' | jq -r .data.id)

# Star it
curl -s -X PATCH $API/notes/$ID/star -H "Authorization: Bearer $TOKEN"

# List notes
curl -s $API/notes -H "Authorization: Bearer $TOKEN"

# Delete it
curl -s -X DELETE $API/notes/$ID -H "Authorization: Bearer $TOKEN"
```

The frontend's own client is `frontend/src/services/api.js` (a small `fetch` wrapper with `authAPI` and `notesAPI`); there is no published SDK.

---

## Limitations

- No rate limiting or login throttling
- No pagination or server-side search
- No validation of `color` / `status` values or field lengths
- No API versioning
- Health endpoints do not check database connectivity
