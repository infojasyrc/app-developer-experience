# Conference Manager

This is an application to give talks about software development

## Content

- [Content](#content)
- [ADE child project](#ade-child-project)
- [Components](#components)
- [Getting started](#getting-started)
  - [Shared database](#shared-database)
  - [Run API](#run-api)
  - [Run Admin](#run-admin)
  - [Run all components](#run-all-components)

## ADE child project

Conference Manager lives in the ADE monorepo, but it is ADE's **reference
child project**: it uses ADE the way an outside repository would, so the next
child projects can copy it.

- Treat `conference-manager/` as the root of its own repository. Components
  do not depend on paths outside it.
- [`.ade/`](.ade/README.md) holds the contract with ADE:
  - declared exceptions (Django admin, MongoDB);
  - sources this child contributes;
  - the `answers.yaml` receipt of every scaffolded artifact.
- New services come from released ADE templates with `appdevexp new`. They
  are never written by hand. See [Adopting ADE](../docs/AdoptingADE.md).
- Agents read ADE conventions through the Knowledge MCP
  ([guide](../docs/KnowledgeMCP.md)).

## Components

Project aliases (`cm-api`, `cm-webapp`, `cm-admin`, `cm-tools`) are used in branches, commits, and pull requests. They are not folder names — see `agents/shared/context/monorepo-paths.md`.

### API: `backend` (`cm-api`)

This service is organized by `backend` and handle all REST operations.
This service is a legacy code using nodejs with javascript and nestjs.

### Admin: `admin` (`cm-admin`)

This service is organized by `admin` and handles the database management.
This service uses Django (with `django-mongodb-backend`) to provide the admin dashboard.

### Webapp: `webapp` (`cm-webapp`)

Next.js frontend for Conference Manager.

### Tools (`cm-tools`)

Observability and local tooling (Keycloak, Unleash, Prometheus, Grafana) live under `backend/` (compose + `tools/`). Local resources shared by several services, such as the MongoDB database, live in [`shared-services/`](shared-services/README.md). There is no `conference-manager-tools/` folder.

## Getting started

Use make command to list all available commands

```bash
make
```

### Shared database

`backend` and `admin` share one MongoDB instance, defined once in
[`shared-services/`](shared-services/README.md). Each service's `make launch-db` (also run by its
`launch-*` targets) delegates there and reuses the database if it is already running, so stopping one
service never stops the database used by the other. `make stop-db` and `make reset-db` affect both.

```bash
make -C shared-services create-volumes
make -C shared-services launch-db
```

Migrating from the previous per-service database: remove the old container once (the data volume is
kept and reused):

```bash
docker rm -f ms-conference-db
make -C shared-services create-volumes launch-db
```

### Run API

```bash
make -C backend build-dev
make -C backend create-volumes
make -C backend install-dependencies
make -C backend launch-local
```

### Run Admin

```bash
make -C admin build-dev
make -C admin create-volumes
make -C admin install-dependencies
make -C admin launch-local
```

### Run Webapp

The webapp compose stack (webapp + storybook) also starts the API and Unleash:

```bash
make -C webapp build-dev
make -C webapp create-volumes
make -C webapp install-dependencies
make -C webapp launch-local
make -C webapp stop-local
```

### Run all components

Launches the shared database, the API (with Unleash) and the webapp. It delegates to
`make -C webapp launch-local`:

```bash
make launch
make stop
```

Run every component's checks or production build from the root:

```bash
make lint
make unit-tests
make build-all
```

`backend`, `webapp` and `admin` expose the ADE standard targets (`help`, `build-dev`, `create-volumes`,
`install-dependencies`, `launch-local`, `stop-local`, `lint`, `unit-tests`, `build-prod`).
Ports come from `HTTP_PORT` in each component's `.env.public` (API `5002`, admin `3001`).
