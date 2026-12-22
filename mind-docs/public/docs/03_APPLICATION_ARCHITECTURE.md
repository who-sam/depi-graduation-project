# MIND Application Architecture

**Document Version:** 1.1  
**Last Updated:** December 2026  
**Repository:** [MIND](https://github.com/who-sam/MIND)

> Code blocks in this document are excerpts of the real source in the MIND repository unless they are labeled as examples.

---

## Table of Contents

1. [Application Overview](#application-overview)
2. [System Architecture](#system-architecture)
3. [Frontend Architecture](#frontend-architecture)
4. [Backend Architecture](#backend-architecture)
5. [Database Design](#database-design)
6. [API Summary](#api-summary)
7. [Authentication & Authorization](#authentication--authorization)
8. [Data Flow](#data-flow)
9. [Known Limitations](#known-limitations)
10. [Error Handling](#error-handling)

---

## Application Overview

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| **Frontend** | React | 18.2 | User interface |
| **Routing** | React Router | 6.x | Client-side routes |
| **Build Tool** | Vite | 5.x | Dev server & production build |
| **Styling** | Tailwind CSS (CDN script) + Font Awesome (CDN) | — | UI styling and icons |
| **Backend** | Go | 1.23 | API server |
| **Framework** | Gin | 1.9.1 | HTTP routing |
| **ORM** | GORM + pgx driver | 1.25.5 | Data access and auto-migration |
| **Database** | PostgreSQL | 15 | Data persistence |
| **Authentication** | golang-jwt (HS256) | v5.2.0 | Stateless auth |
| **Password Hashing** | bcrypt (golang.org/x/crypto) | — | Password storage |

### Application Features

- Sign up and log in (email + password, minimum 6 characters)
- Create, view, edit and delete notes
- Note color (5 options) and status (Note, In Progress, Done, No Status)
- Star/unstar notes, starred-notes page
- Search notes by title (client-side filter)
- Demo account seeded on startup: `demo@example.com` / `demo123456`

---

## System Architecture

### Three-Tier Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                      │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  React SPA served by Nginx (Port 80)                  │  │
│  │  ├─ pages/      (route views)                         │  │
│  │  ├─ components/ (UI elements)                         │  │
│  │  └─ services/api.js (fetch wrapper)                   │  │
│  │  Nginx proxies /api → backend-service:8080            │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↓ HTTP (JSON)
┌─────────────────────────────────────────────────────────────┐
│                      Business Logic Layer                   │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Go API Server (Port 8080)                            │  │
│  │  ├─ cmd/main.go         (routes, CORS, seed user)     │  │
│  │  ├─ internal/handlers   (auth, notes, middleware)     │  │
│  │  ├─ internal/models     (GORM models, JWT, bcrypt)    │  │
│  │  ├─ internal/db         (connection, AutoMigrate)     │  │
│  │  └─ internal/utils      (JSON error helper)           │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↓ SQL (GORM)
┌─────────────────────────────────────────────────────────────┐
│                        Data Layer                           │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  PostgreSQL 15 (Port 5432)                            │  │
│  │  ├─ users table                                       │  │
│  │  └─ notes table (soft delete via deleted_at)          │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Communication Patterns

**Frontend ↔ Backend:**
- Protocol: HTTP (no TLS in the deployed setup)
- Format: JSON
- Authentication: `Authorization: Bearer <token>`
- The SPA calls relative `/api/...` URLs. Nginx (in the cluster) or the Vite dev proxy (locally) forwards them to the backend.

**Backend ↔ Database:**
- GORM with the `gorm.io/driver/postgres` (pgx) driver
- DSN built from `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_PORT`
- `sslmode=disable` (traffic stays inside the cluster)
- GORM's default connection pool settings; no tuning

---

## Frontend Architecture

### Project Structure

```
frontend/
├── index.html            # Loads Tailwind and Font Awesome from CDNs
├── nginx.conf            # SPA fallback + /api proxy to backend-service
├── src/
│   ├── App.jsx           # Routes
│   ├── main.jsx          # Entry point
│   ├── index.css
│   ├── pages/
│   │   ├── LoginPage.jsx
│   │   ├── NotesPage.jsx
│   │   ├── CreateNotePage.jsx
│   │   ├── EditNotePage.jsx
│   │   └── StarredNotesPage.jsx
│   ├── components/
│   │   ├── NoteCard.jsx
│   │   ├── NotesGrid.jsx
│   │   ├── NotesHeader.jsx
│   │   ├── SideMiniMenu.jsx
│   │   ├── Star.jsx
│   │   └── StatusBadge.jsx
│   ├── services/
│   │   └── api.js        # fetch wrapper, authAPI, notesAPI
│   └── data/
│       └── notesData.js  # Static sample data (legacy)
├── Dockerfile            # Multi-stage: node build → nginx
├── Dockerfile.dev
├── package.json
└── vite.config.js        # Dev server on :3000, proxies /api to :8080
```

(`login.html` and `notes.html` at the root are older static prototypes.)

### Routes (src/App.jsx)

```javascript
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import LoginPage from './pages/LoginPage';
import NotesPage from './pages/NotesPage';
import CreateNotePage from './pages/CreateNotePage';
import EditNotePage from './pages/EditNotePage';
import StarredNotesPage from './pages/StarredNotesPage';
import './index.css';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Navigate to="/login" replace />} />
        <Route path="/login" element={<LoginPage />} />
        <Route path="/notes" element={<NotesPage />} />
        <Route path="/create-note" element={<CreateNotePage />} />
        <Route path="/edit-note/:id" element={<EditNotePage />} />
        <Route path="/starred" element={<StarredNotesPage />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

Each page checks `authAPI.isAuthenticated()` (a token exists in localStorage) on mount and redirects to `/login` otherwise. There is no route guard component and no React Context; state is local to each page.

### API Client (src/services/api.js, excerpt)

```javascript
const API_BASE_URL = '/api';

// Helper function to make API requests
async function apiRequest(endpoint, options = {}) {
  const token = localStorage.getItem('token');
  
  const config = {
    headers: {
      'Content-Type': 'application/json',
      ...(token && { Authorization: `Bearer ${token}` }),
      ...options.headers,
    },
    ...options,
  };

  const response = await fetch(`${API_BASE_URL}${endpoint}`, config);
  
  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.error || 'API request failed');
  }

  return response.json();
}
```

`notesAPI` wraps `GET/POST /notes`, `GET/PUT/DELETE /notes/:id` and `PATCH /notes/:id/star`, and returns the `data` field of each response.

---

## Backend Architecture

### Project Structure

```
backend/
├── cmd/
│   └── main.go                     # Entry point: env, DB init, seed, CORS, routes
├── internal/
│   ├── db/
│   │   └── database.go             # GORM connection + AutoMigrate
│   ├── handlers/
│   │   ├── auth_handler.go         # Signup, Login, GetProfile
│   │   ├── auth_middleware.go      # JWT middleware
│   │   └── notes_handler.go        # Notes CRUD + toggle star
│   ├── models/
│   │   ├── user.go                 # User, Note, request/response types
│   │   └── auth.go                 # bcrypt + JWT helpers
│   └── utils/
│       └── response.go             # ErrorJSON / SuccessJSON helpers
├── Dockerfile
├── Dockerfile.dev
├── go.mod
└── go.sum
```

There is no SQL migration file; the schema is created by `AutoMigrate`.

### Routes (cmd/main.go, excerpt)

```go
	// Health check
	r.GET("/health", func(c *gin.Context) {
		c.JSON(200, gin.H{"status": "ok", "message": "Notes API is running"})
	})

	r.GET("/api/health", func(c *gin.Context) {
		c.JSON(200, gin.H{"status": "ok", "message": "Notes API is running"})
	})

	// Auth routes (public)
	auth := r.Group("/api/auth")
	{
		auth.POST("/signup", handlers.Signup)
		auth.POST("/login", handlers.Login)
	}

	// Protected routes
	api := r.Group("/api")
	api.Use(handlers.AuthMiddleware())
	{
		// User routes
		api.GET("/profile", handlers.GetProfile)

		// Notes routes
		api.GET("/notes", handlers.GetNotes)
		api.POST("/notes", handlers.CreateNote)
		api.GET("/notes/:id", handlers.GetNote)
		api.PUT("/notes/:id", handlers.UpdateNote)
		api.DELETE("/notes/:id", handlers.DeleteNote)
		api.PATCH("/notes/:id/star", handlers.ToggleStarNote)
	}

	port := os.Getenv("PORT")
	if port == "" {
		port = "8080"
	}

	log.Printf("Server starting on port %s", port)
	log.Fatal(r.Run(":" + port))
}
```

CORS is a small inline middleware in `main.go` that allows `http://localhost:3000` only (enough for local development; in the cluster the browser talks to the backend through Nginx on the same origin).

### Models (internal/models/user.go)

```go
package models

import (
	"time"

	"gorm.io/gorm"
)

type User struct {
	ID        uint      `json:"id" gorm:"primarykey"`
	Email     string    `json:"email" gorm:"uniqueIndex;not null"`
	Password  string    `json:"-" gorm:"not null"` // password hash, never expose
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
	Notes     []Note    `json:"notes" gorm:"foreignKey:UserID"`
}

type Note struct {
	ID        uint      `json:"id" gorm:"primarykey"`
	UserID    uint      `json:"user_id" gorm:"not null;index"`
	Title     string    `json:"title" gorm:"not null"`
	Content   string    `json:"content"`
	Color     string    `json:"color"`
	Starred   bool      `json:"starred" gorm:"default:false"`
	Status    string    `json:"status" gorm:"default:note"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
	DeletedAt gorm.DeletedAt `json:"-" gorm:"index"`
}

type LoginRequest struct {
	Email    string `json:"email" binding:"required,email"`
	Password string `json:"password" binding:"required,min=6"`
}

type SignupRequest struct {
	Email    string `json:"email" binding:"required,email"`
	Password string `json:"password" binding:"required,min=6"`
}

type AuthResponse struct {
	Token string `json:"token"`
	User  User   `json:"user"`
}
```

### Authentication Middleware (internal/handlers/auth_middleware.go)

```go
package handlers

import (
	"net/http"
	"notes-app/internal/db"
	"notes-app/internal/models"
	"notes-app/internal/utils"
	"strings"

	"github.com/gin-gonic/gin"
)

func AuthMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		// Get token from Authorization header
		authHeader := c.GetHeader("Authorization")
		if authHeader == "" {
			utils.ErrorJSON(c, http.StatusUnauthorized, "Authorization header required")
			c.Abort()
			return
		}

		// Check if token starts with "Bearer "
		if !strings.HasPrefix(authHeader, "Bearer ") {
			utils.ErrorJSON(c, http.StatusUnauthorized, "Invalid authorization header format")
			c.Abort()
			return
		}

		// Extract token
		tokenString := strings.TrimPrefix(authHeader, "Bearer ")

		// Validate token
		claims, err := models.ValidateJWT(tokenString)
		if err != nil {
			utils.ErrorJSON(c, http.StatusUnauthorized, "Invalid or expired token")
			c.Abort()
			return
		}

		// Get user ID from claims
		userID, ok := claims["user_id"].(float64)
		if !ok {
			utils.ErrorJSON(c, http.StatusUnauthorized, "Invalid token claims")
			c.Abort()
			return
		}

		// Fetch user from database
		var user models.User
		if err := db.GetDB().First(&user, uint(userID)).Error; err != nil {
			utils.ErrorJSON(c, http.StatusUnauthorized, "User not found")
			c.Abort()
			return
		}

		// Set user in context
		c.Set("user", user)
		c.Set("user_id", user.ID)

		c.Next()
	}
}
```

---

## Database Design

### Schema

The tables are created by GORM's `AutoMigrate(&models.User{}, &models.Note{})` at startup. The resulting schema is roughly:

| Table | Columns | Indexes |
|-------|---------|---------|
| `users` | `id`, `email` (unique, not null), `password` (bcrypt hash), `created_at`, `updated_at` | unique index on `email` |
| `notes` | `id`, `user_id` (not null), `title` (not null), `content`, `color`, `starred` (default false), `status` (default `note`), `created_at`, `updated_at`, `deleted_at` | `user_id`, `deleted_at` |

- `color` stores a Tailwind color name such as `customyellow`, `customred`, `customgreen`, `customblue`, `custompurple`
- `status` is one of `note`, `todo:inprogress`, `todo:done`, `todo:nostatus`
- Neither is validated by the backend; any string is accepted
- `DELETE` is a GORM soft delete (sets `deleted_at`)
- There is no full-text search index; search happens in the browser

### Entity Relationship

```
┌─────────────────┐
│     users       │
├─────────────────┤
│ id (PK)         │
│ email (unique)  │
│ password (hash) │
│ created_at      │
│ updated_at      │
└─────────────────┘
        │
        │ 1
        │
        │ N
        ▼
┌─────────────────┐
│     notes       │
├─────────────────┤
│ id (PK)         │
│ user_id         │
│ title           │
│ content         │
│ color           │
│ status          │
│ starred         │
│ created_at      │
│ updated_at      │
│ deleted_at      │
└─────────────────┘
```

---

## API Summary

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/health`, `/api/health` | No | Health check |
| POST | `/api/auth/signup` | No | Create account, returns token + user |
| POST | `/api/auth/login` | No | Log in, returns token + user |
| GET | `/api/profile` | Yes | Current user |
| GET | `/api/notes` | Yes | List the user's notes |
| POST | `/api/notes` | Yes | Create a note |
| GET | `/api/notes/:id` | Yes | Get one note |
| PUT | `/api/notes/:id` | Yes | Update a note |
| DELETE | `/api/notes/:id` | Yes | Delete (soft) a note |
| PATCH | `/api/notes/:id/star` | Yes | Toggle starred |

Note responses are wrapped as `{"data": ...}`; auth responses are `{"token": ..., "user": ...}`; errors are `{"error": "..."}`. Full request/response details are in the [API Reference](08_API_REFERENCE.md).

---

## Authentication & Authorization

### JWT

`GenerateJWT` in `internal/models/auth.go`:

```go
// GenerateJWT generates a JWT token for a user
func GenerateJWT(user User) (string, error) {
	secret := []byte(os.Getenv("JWT_SECRET"))
	
	token := jwt.NewWithClaims(jwt.SigningMethodHS256, jwt.MapClaims{
		"user_id": user.ID,
		"email":   user.Email,
		"exp":     time.Now().Add(time.Hour * 24 * 7).Unix(), // 7 days
		"iat":     time.Now().Unix(),
	})

	tokenString, err := token.SignedString(secret)
	if err != nil {
		return "", err
	}

	return tokenString, nil
}
```

- **Algorithm:** HS256, secret from the `JWT_SECRET` environment variable
- **Expiration:** 7 days
- **Refresh tokens / logout on the server:** not implemented (logout just deletes the token from localStorage)
- **Storage:** browser localStorage
- **Authorization:** every notes query filters on `user_id` from the token, so users only see their own notes

---

## Data Flow

### Note Creation Flow

```
1. User fills in CreateNotePage (title, content, color, status)
   ↓
2. notesAPI.create() sends POST /api/notes with the Bearer token
   ↓
3. Nginx proxies /api to backend-service:8080
   ↓
4. AuthMiddleware validates the JWT and loads the user
   ↓
5. CreateNote binds the JSON (title required) and inserts the row with GORM
   ↓
6. 201 {"data": note} is returned
   ↓
7. The page navigates back to the notes list
```

---

## Known Limitations

- No automated tests (backend or frontend)
- No pagination; `GET /api/notes` returns all of a user's notes
- No input validation for `color` / `status`; title length is not limited
- GORM logs every SQL statement (`logger.Info`), which is noisy in production
- CORS only allows `http://localhost:3000`
- No rate limiting on login/signup
- The demo user is created on every fresh database

---

## Error Handling

### Frontend

`apiRequest` throws an `Error` with the backend's `error` message for any non-2xx response; pages catch it, show the message, and on auth errors redirect to `/login`.

### Backend

Handlers return JSON errors directly, for example:

```go
if err := c.ShouldBindJSON(&req); err != nil {
    c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
    return
}
```

| Status | When |
|--------|------|
| 400 | Invalid JSON or failed binding (e.g. missing title, invalid email, password < 6 chars) |
| 401 | Missing/invalid token, unknown user, wrong credentials |
| 404 | Note not found or owned by another user |
| 409 | Email already registered |
| 500 | Database or token generation errors |

---

**Next Document:** [CI/CD Pipeline](04_CICD_PIPELINE.md)
