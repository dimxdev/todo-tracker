**English** | [Bahasa Indonesia](README.id.md)

# Todo Tracker

Todo Tracker is a full-stack todo app made of a REST API and a web frontend that consumes it. You can list, add, complete, and delete todos, and each todo has a title and an optional description.

It was built as a take-home test for a Software Engineer Intern position at FOOM Lab Global. The goal was to show a clean, layered backend and a typed frontend, with the setup kept as short as possible so a reviewer can run it quickly.

## Screenshots

<p align="center">
  <img src="docs/screenshots/todo-tracker-1.webp" width="100%" alt="Todo Tracker" />
</p>
<p align="center">
  <img src="docs/screenshots/todo-tracker-2.webp" width="49%" alt="Todo Tracker" />
  <img src="docs/screenshots/todo-tracker-3.webp" width="49%" alt="Todo Tracker" />
</p>

## Features

- REST API to list, create, update, and delete todos.
- Frontend where you add a todo (title and optional description), toggle it as completed, and delete it.
- Light and dark theme toggle, saved in the browser.
- Loading, empty, and error states in the UI.
- Input validation in the API, with 400 and 404 responses and a JSON error body.
- Database schema managed with Sequelize migrations.

## Tech stack

**Backend:** Node.js (ES modules), Express 5, Sequelize with SQLite, `cors`.

**Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4.

## Architecture

The backend is organized by feature, in layers: **routes** map URLs to controllers, **controllers** handle HTTP (input validation, status codes, responses), **services** hold business logic and data access without touching `req` or `res`, and **models** define the table through Sequelize. Errors go through one centralized middleware. The frontend talks to the API through a single client in `src/lib/api.ts`.

Design choices:

- SQLite, so the reviewer needs no database server. Because Sequelize is the abstraction, moving to Postgres or MySQL only needs a config change.
- One folder per feature (`modules/todo/`) instead of global `models/`, `controllers/`, and `routes/` folders.
- A separate service layer, so business logic can be reused and tested without Express.
- Centralized error handling. Express 5 forwards errors from async handlers, so controllers need no repeated `try/catch`.

## REST API

Base URL: `http://localhost:4000`

| Method | Endpoint | Description | Body |
|---|---|---|---|
| GET | `/todos` | List all todos (newest first) | none |
| POST | `/todos` | Create a todo | `{ "title", "description?", "completed?" }` |
| PUT | `/todos/:id` | Update a todo | `{ "title?", "description?", "completed?" }` |
| DELETE | `/todos/:id` | Delete a todo | none |

A todo has `id` (auto-increment), `title` (string, required), `description` (string, optional), and `completed` (boolean, default `false`). `title` cannot be empty.

```bash
curl -X POST http://localhost:4000/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn Express"}'
```

## Project structure

```
.
├── backend/
│   ├── config/config.cjs     # database connection config
│   └── src/
│       ├── db/               # Sequelize instance
│       ├── modules/todo/     # model, service, controller, routes
│       ├── middleware/       # centralized error handling
│       ├── migrations/       # Sequelize migrations
│       └── server.js         # entry point
└── frontend/
    └── src/
        ├── app/              # pages and layout (App Router)
        ├── features/         # todo components and theme toggle
        ├── lib/api.ts        # HTTP client for the backend
        └── types/todo.ts     # TypeScript types
```

## Getting started

Prerequisite: Node.js. Run the backend and the frontend in two separate terminals.

Environment variables: the backend uses `PORT` (default 4000) and `CORS_ORIGIN` (default `http://localhost:3000`). The frontend uses `NEXT_PUBLIC_API_BASE_URL`. Both folders include a `.env.example`.

**1. Backend**

```bash
cd backend
npm install
cp .env.example .env
npx sequelize-cli db:migrate   # creates the tables in database.sqlite
npm run dev                    # http://localhost:4000
```

**2. Frontend**

```bash
cd frontend
npm install
cp .env.example .env           # sets the API base URL
npm run dev                    # http://localhost:3000
```

Open http://localhost:3000 in a browser.

## Possible improvements

Stronger input validation, pagination and filtering on `GET /todos`, automated tests, optimistic UI updates, user authentication, and deployment.

## Context

Take-home test for a Software Engineer Intern position at FOOM Lab Global.
