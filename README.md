# DevBoard — Advanced (UI + Go + Postgres)

![React](https://img.shields.io/badge/Frontend-React%20%28Vite%29-61DAFB?logo=react&logoColor=white)
![Go](https://img.shields.io/badge/Backend-Go-00ADD8?logo=go&logoColor=white)
![Postgres](https://img.shields.io/badge/Database-PostgreSQL%2016-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Containers-Docker%20%26%20Compose-2496ED?logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/CI-Jenkins-D24939?logo=jenkins&logoColor=white)

The same DevBoard UI as the `master` branch, but the data now comes from a **real backend** instead of fake in-memory data. The project also ships with a **Jenkins DevSecOps pipeline** that lints, scans, tests, builds and publishes the Docker images.

There is no login and no AI here on purpose. The point is to see how the pieces connect.

## Contents

- [Architecture](#architecture)
- [What you need](#what-you-need)
- [Quick start](#quick-start)
- [Part 1: The manual way](#part-1--the-manual-way-do-it-by-hand-to-understand-it)
- [Part 2: Docker Compose](#part-2--the-easy-way-docker-compose)
- [Part 3: make shortcuts](#part-3--the-shortcut-make)
- [Settings (.env)](#settings-live-in-env)
- [API reference](#the-api-for-reference)
- [Folder layout](#folder-layout)
- [CI/CD pipeline (Jenkins)](#cicd-pipeline-jenkins)
- [Docker Hub images](#docker-hub-images)
- [Reports](#pipeline-reports)
- [Troubleshooting](#troubleshooting)

## Architecture

Three pieces talk to each other:

```mermaid
flowchart LR
    B["Browser"] --> F["Frontend<br/>React + Vite"]
    F -- "/api/*" --> G["Backend<br/>Go API"]
    G --> P[("Postgres")]
```

| Piece | What it does |
|-------|--------------|
| **frontend** | The React app. It also forwards anything starting with `/api` to the backend. |
| **backend** | A small Go program that reads and writes the database. |
| **database** | Postgres, with some example projects and tasks loaded on first start. |

## What you need

- **Docker** (with Docker Compose, which comes with Docker Desktop).

That's it. You do **not** need Node, Go or Postgres installed. They all run inside containers.

## Quick start

```bash
git clone https://github.com/NishantBhangale/tws-devboard.git
cd tws-devboard
make up          # creates .env, builds and starts everything
```

Open <http://localhost:8080>. Stop with `make down`.

No `make`? Use `cp .env.example .env && docker compose up --build` instead.

---

## Part 1 — The manual way (do it by hand to understand it)

Run all commands from the project folder. We start the three pieces one by one, the hard way, so you can see exactly what Docker Compose does for you later.

### Step 1: Create a network

Containers can only find each other by name if they are on the same network:

```bash
docker network create devboard-net
```

### Step 2: Build the images

The frontend and backend are our code, so we build an image for each. The database is the official Postgres image, so there is nothing to build for it.

```bash
docker build -t devboard-frontend ./frontend
docker build -t devboard-backend ./backend
```

The first build downloads base images and compiles the code, so it can take a few minutes. Later builds are much faster.

### Step 3: Run the database

We name it `postgres`. The backend looks for it by that exact name. The `-v` line loads the example data the first time it starts.

```bash
docker run -d --name postgres --network devboard-net \
  -e POSTGRES_USER=devboard \
  -e POSTGRES_PASSWORD=devboard \
  -e POSTGRES_DB=devboard \
  -v "$PWD/init/postgres":/docker-entrypoint-initdb.d:ro \
  -p 5432:5432 \
  postgres:16-alpine
```

### Step 4: Run the backend

We name it `backend` (the frontend looks for this name). `POSTGRES_URL` tells it how to reach the database. Notice it uses the name `postgres`.

```bash
docker run -d --name backend --network devboard-net \
  -e PORT=8080 \
  -e POSTGRES_URL="postgres://devboard:devboard@postgres:5432/devboard?sslmode=disable" \
  -p 8081:8080 \
  devboard-backend
```

### Step 5: Run the frontend

It serves the app on port 4173 inside the container. We map it to 8080 on your machine.

```bash
docker run -d --name frontend --network devboard-net \
  -p 8080:4173 \
  devboard-frontend
```

### Step 6: Open it and check

Open <http://localhost:8080>. You should see the DevBoard dashboard with some example tasks. If the page shows an error for a second on first load, the backend is still starting up. Just refresh.

Then check the wiring from the terminal:

```bash
curl http://localhost:8081/health                      # backend says OK
curl "http://localhost:8080/api/tasks?project_id=1"    # app -> backend -> database
```

### Step 7: Stop and clean up

```bash
docker rm -f frontend backend postgres
docker network rm devboard-net
```

### The one thing to remember: names

- The backend finds the database using the name `postgres` (see `POSTGRES_URL`).
- The frontend finds the backend using the name `backend` (see `frontend/vite.config.js`).

Those container names must match, and they only work because everything is on the same `devboard-net` network.

That is a lot of typing, and you have to start things in the right order. This is exactly the problem Docker Compose solves.

---

## Part 2 — The easy way: Docker Compose

Compose does everything from Part 1 (the network, the names, the order, the environment values) from one file, `docker-compose.yml`.

First, create your settings file (one time only). Compose reads it to fill in passwords and ports, so the stack won't start without it:

```bash
cp .env.example .env
```

Then start everything with one command:

```bash
docker compose up --build
```

The first build can take a few minutes. When it is done, open <http://localhost:8080>.

Stop it:

```bash
docker compose down
```

| Piece | Open in browser / curl | Notes |
|-------|------------------------|-------|
| Frontend | <http://localhost:8080> | the app; forwards `/api` to the backend |
| Backend | <http://localhost:8081/health> | the Go API (the app uses it via `/api`) |
| Postgres | `localhost:5432` | user / password: `devboard` / `devboard` |

---

## Part 3 — The shortcut: make

You don't have to remember the Compose commands. Run `make` to see what is available:

```bash
make           # list all commands
make setup     # create your .env file (first time only)
make up        # build and start everything
make down      # stop everything
make logs      # watch the logs
make reset     # wipe the database and start fresh
make smoke     # quick check that everything works
```

`make up` creates `.env` for you automatically, so it is the simplest way to start.

`make` is optional. It is already available on Linux and macOS (on macOS you may need Xcode Command Line Tools: `xcode-select --install`). On Windows, use WSL or run the `docker compose` commands from Part 2 directly.

## Settings live in `.env`

All the changeable values (passwords, ports) live in one file. The first time, copy the example:

```bash
cp .env.example .env     # or: make setup
```

`.env.example` is the template kept in git. Your real `.env` is ignored by git, so in a real project your secrets never get committed.

## The API (for reference)

The browser calls these as `/api/...`. The backend serves them at the root.

| Method | Path | What it does |
|--------|------|--------------|
| GET | `/projects` | list projects |
| POST | `/projects` | create a project |
| GET | `/tasks?project_id=N` | list tasks in a project |
| POST | `/tasks` | create a task |
| PATCH | `/tasks/:id` | update a task (for example, change status) |
| GET | `/search?q=&project_id=N` | search tasks by title |
| GET | `/health` | health check |

## Folder layout

```text
.
├── Jenkinsfile          CI/CD pipeline (see docs/JENKINS_SETUP.md)
├── docker-compose.yml   starts frontend + backend + postgres together
├── Makefile             short commands (make up, make down, ...)
├── .env.example         template for settings (copy to .env)
├── frontend/            React app (Vite). Serves the UI, forwards /api
├── backend/             Go API (main.go + Dockerfile)
├── init/postgres/       schema + example data, loaded on first start
└── docs/
    ├── JENKINS_SETUP.md full Jenkins setup guide
    └── images/          screenshots used in the docs
```

---

## CI/CD pipeline (Jenkins)

Every push to `main` runs a Jenkins pipeline on a dedicated build agent labelled `dev`. It checks code quality and security first, builds and scans the Docker images, runs the tests, and only then pushes the images to Docker Hub.

![Jenkins pipeline stage view](docs/images/jenkins-pipeline.png)

```mermaid
flowchart LR
    A["Checkout Source"] --> B["Archive Previous Reports"]
    B --> C["Verify Toolchain"]
    C --> D["Lint and Static Analysis"]
    D --> E["Secret Scan - Gitleaks"]
    E --> F["Dependency Vulnerability Scan"]
    F --> G["Build and Scan Docker Images"]
    G --> H["SonarCloud Quality Gate"]
    H --> I["Unit Tests"]
    I --> J["Push Images to Docker Hub"]
```

| # | Stage | What it does | Fails the build? |
|---|-------|--------------|------------------|
| 1 | Checkout Source | Clones `main`, sets the 12-character commit SHA and names the build `#<number> - <sha>` | Yes |
| 2 | Archive Previous Reports | Zips the last build's `reports/` into `reports_archive/` and empties `reports/` | Yes |
| 3 | Verify Toolchain | Prints the Go, Node and npm versions | Yes |
| 4 | Lint and Static Analysis | `npm run lint` for the frontend, `go fmt` and `go vet` for the backend | Lint errors and `go vet` |
| 5 | Secret Scan - Gitleaks | Scans the git history for leaked secrets | Yes, on a leak |
| 6 | Dependency Vulnerability Scan | `npm audit` and `govulncheck` | `npm audit` only |
| 7 | Build and Scan Docker Images | Hadolint on each Dockerfile, build, then Trivy scan | Build errors only (scans are report-only) |
| 8 | SonarCloud Quality Gate | Static analysis, waits for the quality gate | Yes, if the gate fails |
| 9 | Unit Tests | `npm run test` and `go test ./...` | Yes |
| 10 | Push Images to Docker Hub | Pushes the `<sha>` and `latest` tags | Only runs if everything above passed |

After every build, a `post` step archives all reports and logs out of Docker Hub, even when the build fails.

**Setting up Jenkins from scratch** (master and agent nodes, plugins, tools, credentials, webhook): see **[docs/JENKINS_SETUP.md](docs/JENKINS_SETUP.md)**.

## Docker Hub images

The pipeline publishes two images, each tagged with the commit SHA and `latest`.

![Docker Hub repositories](docs/images/docker-hub-repositories.png)

| Image | Pull |
|-------|------|
| Frontend | `docker pull nishant9272/devboard-frontend:latest` |
| Backend | `docker pull nishant9272/devboard-backend:latest` |

### Run the published images

Use the same steps as Part 1, but skip the builds and use the Docker Hub image names. The network and container names must stay `devboard-net`, `postgres`, `backend` and `frontend`.

```bash
docker network create devboard-net

docker run -d --name postgres --network devboard-net \
  -e POSTGRES_USER=devboard -e POSTGRES_PASSWORD=devboard -e POSTGRES_DB=devboard \
  -v "$PWD/init/postgres":/docker-entrypoint-initdb.d:ro \
  postgres:16-alpine

docker run -d --name backend --network devboard-net \
  -e PORT=8080 \
  -e POSTGRES_URL="postgres://devboard:devboard@postgres:5432/devboard?sslmode=disable" \
  -p 8081:8080 \
  nishant9272/devboard-backend:latest

docker run -d --name frontend --network devboard-net \
  -p 8080:4173 \
  nishant9272/devboard-frontend:latest
```

### Roll back to an earlier version

Every build is tagged with its 12-character commit SHA (visible in the Jenkins build name, for example `#30 - 133d1937e82f`). To roll back, run the older tag instead of `latest`:

```bash
docker run -d --name backend --network devboard-net \
  -e PORT=8080 \
  -e POSTGRES_URL="postgres://devboard:devboard@postgres:5432/devboard?sslmode=disable" \
  -p 8081:8080 \
  nishant9272/devboard-backend:<commit-sha>
```

## Pipeline reports

Each build writes its reports to the `reports/` folder in the Jenkins workspace and archives them as build artifacts (even when the build fails). At the start of the next build, the previous reports are zipped into `reports_archive/reports_<date>_<time>.zip` (IST) and `reports/` is emptied.

| Report | Produced by |
|--------|-------------|
| `lint_frontend.txt` | `npm run lint` |
| `gofmt_backend.txt`, `govet_backend.txt` | `go fmt`, `go vet` |
| `gitleaks_report.json` | Gitleaks |
| `npm_audit_frontend.json` | `npm audit` |
| `govulncheck_backend.json` | govulncheck |
| `hadolint_frontend.txt`, `hadolint_backend.txt` | Hadolint (Dockerfile lint) |
| `trivy_frontend.txt`, `trivy_backend.txt` | Trivy (HIGH and CRITICAL image vulnerabilities) |
| `sonar_frontend.txt`, `sonar_backend.txt` | SonarCloud scanner output |
| `test_frontend.txt`, `test_backend.txt` | Unit tests |

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Page shows an error right after `up` | The backend is still starting. Refresh after a few seconds. |
| `compose` complains about missing values | Run `cp .env.example .env` (or `make setup`). |
| Port 8080, 8081 or 5432 already in use | Stop the other program, or change the ports in `.env`. |
| Database has old or broken data | `make reset` wipes the database and starts fresh. |
| Pipeline problems | See the troubleshooting table in [docs/JENKINS_SETUP.md](docs/JENKINS_SETUP.md#troubleshooting). |