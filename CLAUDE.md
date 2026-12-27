# CLAUDE.md

This is a monorepo that handles multiple packages: services for RESTful
and GraphQL APIs, mobile app templates, DevOps pipeline templates, Terraform
infrastructure as code, and a conference management solution.

> **For exact filesystem paths** see `agents/shared/context/monorepo-paths.md`.
> That file is the single source of truth for all directory locations.

---

## Solutions

1. **Conference Manager** — Full solution and ADE's reference **child project** (`conference-manager/.ade/`): Django admin, NestJS RESTful API, Next.js webapp
2. **Backend Services** — RESTful (FastAPI, NestJS) and GraphQL (NestJS) templates
3. **Mobile App Templates** — React Native and Expo templates using TypeScript
4. **DevOps Pipelines** — CI/CD pipelines for containers and IaC (Terraform, Bicep)
5. **Infrastructure as Code** — AWS (Terraform) and Azure (Bicep) deployments
6. **Knowledge MCP** — runtime service that exposes ADE conventions to other repos/agents (`tools/knowledge-mcp/`)
7. **ADE Core** — engine behind scaffolding and knowledge: manifests, rendering, release resolution, plan/apply (`tools/ade-core/`); `appdevexp new` (`cli/`) uses it to scaffold child projects — see `docs/AdoptingADE.md`

---

## Key Project Locations

See `agents/shared/context/monorepo-paths.md` for canonical paths.

| Area | Root Path |
|---|---|
| Conference Manager | `conference-manager/` |
| Backend services | `backend/` |
| Mobile templates | `mobile-app/` |
| DevOps pipeline templates | `devops/` |
| Infrastructure (AWS) | `cloud/terraform/aws` |
| Infrastructure (Azure) | `cloud/terraform/azure` |
| GitHub Actions | `.github/workflows/` |
| AI Agents | `agents/` |
| Knowledge MCP | `tools/knowledge-mcp/` |
| ADE Core (template engine) | `tools/ade-core/` |
| Architecture decisions | `docs/adr/` |
| Team/process standards | `docs/standards/` |

### Conference Manager project aliases

Short names for branches, commits, PR checkboxes, and agent plans. They are **not** directory names. Full map: `agents/shared/context/monorepo-paths.md`.

| Project alias | Resolves to |
|---|---|
| `cm-api` | `conference-manager/backend/` |
| `cm-webapp` | `conference-manager/webapp/` |
| `cm-admin` | `conference-manager/admin/` |
| `cm-tools` | observability files under `conference-manager/backend/` (no dedicated folder) |

---

## Key Architectural Concepts

- **DDD** — All services use Domain Driven Design to organize features
- **Clean Architecture** — Separation of domain, application, and infrastructure layers
- **Container-first** — Every service ships as an optimized container image (source only). `CONTAINER_RUNTIME` selects `docker`, `podman`, or `container` (default `docker` in `.env.public`).
- **Makefile is the Unified CLI Facade** — every package is driven through Make. Callers do not invoke the container engine by hand. Container-first (no host `npm` / `node` / `python`) applies to services and websites on Linux or macOS; IaC under `cloud/` uses the host Terraform CLI via Make, not containers. See `docs/adr/0001-makefile-unified-cli-facade.md`.
- **Environment files** — Service variables sit at the top of `.env.public` with no blank line between them. After one blank line, development variables follow in this order: `PROJECT_NAME`, `COMPOSE_PROJECT_NAME`, `PLATFORM`, `CONTAINER_RUNTIME`. `PROJECT_NAME` is the image namespace. Full layout: `agents/shared/context/development-guidance.md`.

---

## Metrics

- **Coverage:** 80% minimum per component
- **Container image size:** Optimized — only source code, no dev dependencies

## Agent Execution Guardrails

This session's actual allow/deny list is `.claude/settings.json` (enforced by
the harness). Its source of truth — the *why* and the matching state of this
rule in Cursor — is `agents/shared/context/tool-policy.md`. Read-only
inspection and routine `make lint`/`make unit-tests`/`make build-*` run
without asking; `terraform apply`/`destroy`, `make destroy*`,
`make bootstrap-all*`, and the AWS bootstrap `.mk` files always require an
explicit human go-ahead in the same turn, even if a prior similar command was
approved. If you ever need a permission `settings.json` doesn't grant, treat
that as a signal to ask, not to route around it.

---

## Pull Requests

When an implementation plan requires opening a pull request, the PR body MUST be
built from `.github/pull_request_template.md` (all headings kept, applicable
boxes ticked, sections filled) — never a custom body. Rule and details:
`docs/standards/pull-requests.md`. Never push to `main`; branch → PR.
Do not add AI-tool attribution to the PR body (no "Generated with …",
"Made by …", robot emoji, or `Co-Authored-By` lines).

---

## Common Tasks

Before running any agent task, read:
```bash
cat agents/shared/context/monorepo-paths.md
```

Backend templates (`FASTAPI_REST`, `NESTJS_REST`, `NESTJS_GQL`) are container-first. From the template directory:

```bash
cd backend/<template> && make help
```

Shared Make targets: `build-dev`, `create-volumes`, `install-dependencies`, `launch-local`, `lint`, `unit-tests`, `build-prod`. FastAPI `create-volumes` creates the external DB volume plus the packages volume. NestJS `create-volumes` creates the packages volume plus external app DB and Unleash DB volumes. Never run host `npm`, `node`, or `nvm` (NestJS) or `python`, `uv`, or `poetry` (FastAPI).