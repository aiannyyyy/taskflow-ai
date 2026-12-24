# TaskFlow AI

A task manager with a FastAPI backend, a React frontend and PostgreSQL, packaged with Docker Compose and Kubernetes manifests. I built it to practise Python APIs and containers.

## Features

- Register and log in with JWT tokens (passwords hashed with bcrypt)
- Create, edit, complete and delete tasks with priority and due date; each user only sees their own tasks
- Helper endpoints:
  - `GET /tasks/ai-summary`: counts of pending and overdue tasks
  - `GET /tasks/ai-plan`: today's plan, pending tasks sorted by priority
  - `POST /tasks/ai-suggest`: suggested priority, due date and subtasks

  These are rule-based for now. They are the place where an LLM call would go later.

## Stack

| Part | Tech |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy, Pydantic, python-jose (JWT), passlib/bcrypt |
| Frontend | React, TypeScript, Vite, Tailwind CSS, React Router, Axios |
| Database | PostgreSQL 16 |
| Deployment | Docker Compose with an nginx reverse proxy, Kubernetes manifests (`k8s/`) |

## Run with Docker Compose

Create a `.env` file next to `docker-compose.yml`:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=change-me
POSTGRES_DB=taskflow
DATABASE_URL=postgresql://postgres:change-me@db:5432/taskflow
SECRET_KEY=any-long-random-string
```

Then start everything:

```bash
docker compose up --build
```

- Frontend: http://localhost
- API docs (Swagger): http://localhost:8000/docs

## Run on Kubernetes

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
```

`k8s/secret.yaml` holds placeholder values for local clusters only. Replace them before using it anywhere real.

## Project structure

```
backend/app/
  core/       settings, database session, password hashing and JWT
  models/     SQLAlchemy models (User, Task)
  routers/    auth and task routes
  schemas/    Pydantic request and response models
  services/   current-user lookup from the token
frontend/src/
  pages/      Login, Register, Dashboard
  components/ Navbar, TaskCard
  context/    auth state
  services/   API client
k8s/          namespace, Postgres, backend, frontend, ingress, secret
```
