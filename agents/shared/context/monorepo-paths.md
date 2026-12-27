# Monorepo Paths — Source of Truth

Canonical paths for the ADE monorepo. Derived from `CLAUDE.md`.
All agents and skills MUST read this file before referencing any directory.
Never hardcode paths in AGENT.md or SKILL.md — always derive from here.

---

## Infrastructure

| Alias | Resolved Path | Description |
|---|---|---|
| `TERRAFORM_ROOT` | `cloud/terraform/` | Root of all Terraform modules (AWS + Azure) |
| `TERRAFORM_AWS` | `cloud/terraform/aws/` | AWS-specific Terraform modules |
| `TERRAFORM_AZURE` | `cloud/terraform/azure/` | Azure-specific Terraform modules |
| `INFRA_PLANS` | `agents/infrastructure/plans/` | Agent-produced plan artifacts (INFRA_PLAN.md) |
| `AWS_INFRA_MAP` | `agents/shared/context/aws-infrastructure-map.md` | Durable dual-IAM-system / provider-alias / bootstrap-order map |

## Conference Manager

| Alias | Resolved Path | Description |
|---|---|---|
| `CONF_ROOT` | `conference-manager/` | Conference Manager solution root. ADE reference child project: treat it as the root of its own repo |
| `CONF_ADE` | `conference-manager/.ade/` | Child contract with ADE: `knowledge.yaml` (exceptions, contributions), `answers.yaml` receipt, `proposals/` |
| `WEBAPP_ROOT` | `conference-manager/webapp/` | Next.js webapp (migration target) |
| `WEBAPP_LEGACY` | `conference-manager/webapp/legacy/` | Legacy React source |
| `WEBAPP_SRC` | `conference-manager/webapp/src/` | Next.js webapp source code |
| `WEBAPP_APP` | `conference-manager/webapp/src/app/` | Next.js App Router routes |
| `CONF_API` | `conference-manager/backend/` | RESTful API service |
| `CONF_ADMIN` | `conference-manager/admin/` | Django admin service |
| `CONF_SHARED` | `conference-manager/shared-services/` | Local resources shared by cm-api and cm-admin (MongoDB) |
| `FRONTEND_PLANS` | `conference-manager/webapp/plans/` | MIGRATION_PLAN.md lives here |

> `CONF_API` (`conference-manager/backend/`) is the Conference Manager API. Do not confuse it with `BACKEND_ROOT` (`backend/`), the service templates.

### Project aliases (branches, commits, PRs, agent plans)

Short names used in git history. They are **not** directory names. When a plan, branch, commit, or PR checkbox says `cm-api`, resolve it to the path below before touching files.

| Project alias | Resolves to | Notes |
|---|---|---|
| `cm-api` | `conference-manager/backend/` | Same as `CONF_API` |
| `cm-webapp` | `conference-manager/webapp/` | Same as `WEBAPP_ROOT` |
| `cm-admin` | `conference-manager/admin/` | Same as `CONF_ADMIN` |
| `cm-tools` | `conference-manager/backend/` compose + `tools/`, `conference-manager/shared-services/` | Observability (Keycloak, Unleash, Prometheus, Grafana) and the shared MongoDB (`CONF_SHARED`). No `conference-manager-tools/` folder. |
| `status-aggregator` | — | Planned. Listed in the PR template only; no path yet. |

Use git aliases in branch names (`cm-api/feat/...`), commit scopes (`feat(cm-api):`), PR checkboxes, and agent suggested commits. Use the resolved path in `cd`, Makefiles, and filesystem commands.

## Backend service Templates

| Alias | Resolved Path | Description |
|---|---|---|
| `BACKEND_ROOT` | `backend/` | All service templates |
| `FASTAPI_REST` | `backend/fastapi-rest-tpl/` | FastAPI RESTful template |
| `NESTJS_REST` | `backend/nestjs-rest-tpl/` | NestJS RESTful template |
| `NESTJS_GQL` | `backend/nestjs-gql-tpl/` | NestJS GraphQL template |

## DevOps Pipeline Templates

| Alias | Resolved Path | Description |
|---|---|---|
| `DEVOPS_ROOT` | `devops/` | All pipeline templates |
| `CI_AWS_BACKEND` | `devops/ci-aws-backend.yml` | CI for backend microservices → AWS ECR |
| `CI_AWS_WEBAPP` | `devops/ci-aws-webapp.yml` | CI for webapp → AWS ECR |
| `DEPLOY_INFRA` | `devops/deploy_infrastructure/` | Terraform plan/apply/destroy pipelines |
| `GHA_WORKFLOWS` | `.github/workflows/` | GitHub Actions workflow files |
| `PIPELINE_REPORTS` | `.github/debug-reports/` | Agent-produced debug reports |

## Mobile App Templates

| Alias | Resolved Path | Description |
|---|---|---|
| `MOBILE_ROOT` | `mobile-app/` | All mobile templates |
| `MOBILE_RN` | `mobile-app/whitewalker/` | React Native template |
| `MOBILE_EXPO` | `mobile-app/caraxes/` | Expo template |

## CLI Tooling

| Alias | Resolved Path | Description |
|---|---|---|
| `CLI_ROOT` | `cli/` | `appdevexp` CLI (Python): `new service` / `list` scaffolding from released templates (embeds `ADE_CORE`), plus conventional commits |

## Runtime tools

| Alias | Resolved Path | Description |
|---|---|---|
| `KNOWLEDGE_MCP` | `tools/knowledge-mcp/` | Knowledge MCP server (runtime service, not a bootstrap template); adapter over `ade_core.knowledge` |
| `ADE_CORE` | `tools/ade-core/` | ADE core engine: knowledge domain, `template.yaml` manifests, rendering, artifact sources, plan/apply scaffolding, artifacts index (not a bootstrap template) |

## Shared Documentation

| Alias | Resolved Path | Description |
|---|---|---|
| `ADR_ROOT` | `docs/adr/` | Architecture Decision Records |
| `TEAM_STANDARDS` | `docs/standards/` | Team/process standards — commit types, branching, PR process, release strategy |
| `TOOL_POLICY` | `agents/shared/context/tool-policy.md` | Agent execution guardrails (what agents may run autonomously) and the per-vendor enforcement matrix |

## Agent Outputs

| Alias | Resolved Path | Description |
|---|---|---|
| `AGENTS_ROOT` | `agents/` | All agent definitions |
| `SHARED_CONTEXT` | `agents/shared/context/` | This directory |
| `FRONTEND_OUTPUT` | `agents/frontend/frontend-planner/output/` | Migration plans |
| `INFRA_OUTPUT` | `agents/infrastructure/infra-planner/output/` | Infra plans |
| `PIPELINE_OUTPUT` | `agents/infrastructure/pipeline-debugger/output/` | Debug reports |

---

## How agents use this file

```bash
# Step 1 — always first
cat agents/shared/context/monorepo-paths.md

# Step 2 — set the aliases you need
TERRAFORM_AWS="cloud/terraform/aws"
WEBAPP_ROOT="conference-manager/webapp"

# Step 3 — use aliases in all commands
find $TERRAFORM_AWS -name "*.tf"
grep -rn "useState" $WEBAPP_ROOT/src/
```

---

## Change protocol

If any path changes in the monorepo:
1. Update **only this file**
2. Update `CLAUDE.md` Key Project Locations section to match
3. All agents and skills pick up the change automatically
4. Never update paths in individual SKILL.md or AGENT.md files