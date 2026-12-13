<p align="center"><img src="mocktale.svg" alt="Mocktale" width="96"></p>

# Mocktale

A self-hosted API mock server. Define endpoints in a web UI, and Mocktale serves realistic responses for them so front-end and integration work can start before the real backend exists.

![React](https://img.shields.io/badge/UI-React%20%2B%20Vite-61DAFB)
![Express](https://img.shields.io/badge/service-Express-000000)
![SQLite](https://img.shields.io/badge/storage-SQLite-003B57)
![Docker](https://img.shields.io/badge/deploy-Docker%20%2F%20GHCR-2496ED)

## Features

- **Projects:** group mock APIs by application or team; each project gets its own base path.
- **Any method, any path:** define `GET`, `POST`, `PUT`, `DELETE` and more, with path parameters.
- **Request matching:** a mock responds only when the request matches its rules:
  - required headers
  - JSON body, matched exactly or validated against a JSON Schema (via [Ajv](https://ajv.js.org/))
- **Configurable responses:** set the HTTP status code and JSON body for each mock.
- **Built-in tester:** send requests to a mock from the UI and inspect the response.
- **Management API with Swagger docs** at `/api-docs`.
- **Single container:** the service serves the built UI, so everything runs on one port.

## How it works

```text
           ┌──────────────────────────── Docker image ───────────────────────────┐
Browser ──▶│  Express service :3000                                              │
           │   ├─ /              React UI (static build)                         │
           │   ├─ /projects      Project management API                          │
           │   ├─ /apis          Mock definition API                             │
           │   ├─ /api-docs      Swagger UI                                      │
           │   └─ /mock/:projectId/*  ──▶ match method, path, headers, body ──▶ response
           │                                      │                              │
           │                                   SQLite                            │
           └─────────────────────────────────────────────────────────────────────┘
```

Your application calls `http://<host>:3000/mock/<projectId>/<your-path>`. Mocktale finds the mock definitions for that project and path, applies the header and body rules in order, and returns the first match. If nothing matches, it returns `404`.

## Quick start

### Docker

```sh
docker build -t mocktale .
docker run -p 3000:3000 mocktale
```

Open <http://localhost:3000>. Images are also built and published to GitHub Container Registry by the workflows in `.github/workflows/`.

### Build scripts

The scripts build the UI, copy it into the service, install dependencies and build a Docker image tagged with the current git branch.

```sh
./build.sh                                  # Linux / macOS
.\build.ps1                                 # Windows (PowerShell)
.\build.ps1 -ContainerTool podman           # use Podman instead of Docker
```

### Manual

```sh
cd ui && npm install && npm run build && cd ..
cp -r ui/dist service/static
cd service && npm install && node index.js
```

## Example

Create a project and a mock in the UI (for example `POST /users` returning `201` with `{"id": 42}`), then:

```sh
curl -X POST http://localhost:3000/mock/1/users \
     -H "Content-Type: application/json" \
     -d '{"name": "Ada"}'
# {"id": 42}
```

## Project layout

```text
ui/          React + Vite + Tailwind CSS front end
service/     Express service, SQLite access, mock matching, Swagger spec
Dockerfile   Multi-stage build producing a single image
build.sh / build.ps1   One-step build for Linux/macOS and Windows
```

## Roadmap

- Response delays and failure injection for resilience testing
- Import mocks from an OpenAPI specification
- Request log per project

## Contributing

Issues and pull requests are welcome.
