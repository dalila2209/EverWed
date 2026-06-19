# EverWed

EverWed is a wedding planning platform built as a responsive web app with a React frontend, a Spring Boot REST API, and MySQL.

## Phase 0 Scope

- React frontend scaffold.
- Spring Boot backend scaffold.
- MySQL local infrastructure with Docker Compose.
- Environment examples for local development.
- CORS configuration for the frontend.
- Spring Boot to MySQL connection settings.
- Flyway database migrations with the initial EverWed schema.
- Initial package and folder structure for the MVP modules.

## Requirements

- Node.js 24+
- Java 21+
- Docker Desktop

Maven is not required globally because the backend includes the Maven Wrapper.

## Setup

```powershell
npm install
npm install --prefix frontend
docker compose up -d
```

Local `.env` files are already prepared for development. Use the `.env.example` files as the source of truth when creating a new environment.

## Run

Frontend:

```powershell
npm run dev --prefix frontend
```

Backend:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

From the repository root you can also use:

```powershell
npm run dev:frontend
npm run dev:backend
npm run verify
```

Health check:

```powershell
Invoke-RestMethod http://localhost:8080/api/health
```

## Project Structure

```text
frontend/     React application
backend/      Spring Boot REST API
infra/        Local infrastructure assets
docs/         Project notes and planning
```

## Phase 0 External Tasks

The local infrastructure is ready. The remaining Phase 0 tasks need an authenticated external account:

- Create the GitHub repository.
- Add this local repository as the GitHub remote.
- Create a GitHub Project or Trello board for the backlog in `docs/backlog.md`.
