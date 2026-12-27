# Plan: Conference Manager as ADE's reference child project

## Goal
Make `conference-manager/` behave as an ADE **child project** while it stays
in the monorepo, so that it is the example the next child projects copy
([`docs/AdoptingADE.md`](../AdoptingADE.md)). Today it inherits rules, CI, nx
and infra from the monorepo root, and does not consume ADE the way an outside
repository would.

Child contract: treat `conference-manager/` as the root of its own repository.
- It does not reference ADE paths outside itself.
- It consumes ADE only as released artifacts:
  - templates through `appdevexp`;
  - conventions through the Knowledge MCP;
  - CI through reusable workflows.
- It owns `.ade/`.

The only exception is workflows: GitHub reads them only from the root
`.github/workflows/`, so ADE and child workflows live there side by side,
under a naming convention.

## Scope
- Affected component(s): `conference-manager` (`cm-api`, `cm-webapp`,
  `cm-admin`, `cm-tools`), `tools/ade-core`, `.github`, agent configuration,
  docs.
- Files to touch (estimate), one PR per workstream:
  - **A + E: contract and docs.**
    - `conference-manager/.ade/**`;
    - `tools/ade-core/src/ade_core/{adapters/inspector.py,knowledge/gaps.py,knowledge/data/reference.yaml}` and tests;
    - `docs/AdoptingADE.md`, `conference-manager/README.md`, `README.md`,
      `CLAUDE.md`, `.cursor/rules/000-core.mdc`,
      `agents/shared/context/monorepo-paths.md`;
    - this plan.
  - **B: conventions.**
    - `conference-manager/**/.env.public`, Makefiles, docker-compose files,
      `project.json`;
    - `MS_PORT` → `HTTP_PORT` usages.
  - **C: agent adapters.**
    - `conference-manager/{AGENTS.md,CLAUDE.md,.mcp.json.example}`;
    - `.cursor/rules/conference-manager.mdc`.
  - **D: CI convention.**
    - `.github/workflows/{reusable_*,child_cm_*}.yml`;
    - removal of `{pull_request,ci}_cm_components.yml`;
    - `.github/actions/get-changed-packages/get-changed-packages.sh`;
    - `.github/dependabot.yml`;
    - `docs/standards/ci-workflows.md`.
- Out of scope (explicit):
  - **AWS infrastructure** (`cloud/terraform/aws`): its relocation into the
    child is planned in
    [`20261227-cm-infra-relocation.md`](./20261227-cm-infra-relocation.md).
  - **Moving CM to its own repository:** it stays in the monorepo on purpose.
  - **Rewriting the Django admin or moving off MongoDB.** Both are declared
    exceptions.

## Contract / interface
- `conference-manager/.ade/knowledge.yaml` (`ade_knowledge: 1`, format from
  [analysis §6.1](../analysis/ade-scaffolding-and-knowledge-platform.md)).
  - It declares the exceptions (Django admin, MongoDB), the sources the child
    contributes, and the conventions inherited from the host repo
    (`inherited_from_host`, an extension for children hosted inside ADE).
- `ProjectInspector` also reads `HTTP_PORT` from the root's first-level
  `*/.env.public`.
  - A standalone child with several components gets a free port.
  - Monorepo behavior is unchanged: `backend/*/.env.public` is still read.
- `compare_gaps` reads `source` for the Conference Manager exception from
  `reference.yaml`, and the exception text now matches reality: the API
  (`cm-api`) is NestJS, the admin (`cm-admin`) is Django, and the database is
  MongoDB.
- **CI convention (PR D):**

  | File | Owner | Trigger | Contents |
  |---|---|---|---|
  | `reusable_*.yml` | ADE | `workflow_call` only | Generic and parameterized |
  | `child_<alias>_<lifecycle>.yml` | child | `pull_request` / `push` / `workflow_dispatch` | Thin caller of `reusable_*` |
  | anything else | ADE | — | ADE's own CI |

  The required status check `pr-gate-cm-components` (`ruleset.json`) keeps
  its name.

## Implementation steps
1. **A, contract.**
   - Add `conference-manager/.ade/` (`knowledge.yaml`, `README.md`,
     `proposals/`). No `answers.yaml` until the first `appdevexp new`: no
     receipt is invented for components that were not generated.
   - Correct the documented exception in `reference.yaml` and let
     `compare_gaps` read its `source`.
   - Extend `inspect_project` and add tests.
2. **E, docs.**
   - Add "Reference child" to `docs/AdoptingADE.md`.
   - Add "ADE child project" to `conference-manager/README.md`.
   - Correct the stack descriptions in `README.md`, `CLAUDE.md` and
     `000-core.mdc`.
   - Add `CONF_ADE` to `monorepo-paths.md`.
3. **B, conventions.**
   - Run `compare_gaps` per component.
   - `.env.public` layout: service variables first; then one blank line and
     `PROJECT_NAME`, `COMPOSE_PROJECT_NAME`, `PLATFORM`, `CONTAINER_RUNTIME`.
   - Remove the stale `REACT_APP_*` and Firebase variables from the root
     `.env.public`.
   - Rename `MS_PORT` to `HTTP_PORT`, with distinct ports for `cm-api` and
     `cm-admin`.
   - Standard Make targets in every component, and scope `docker-clean` in
     the root Makefile to `COMPOSE_PROJECT_NAME`.
   - Rename the nx projects to `cm-api`, `cm-webapp` and `cm-admin`.
4. **C, agent adapters.**
   - Add thin `AGENTS.md` and `CLAUDE.md` (`@AGENTS.md`) adapters that point
     to the Knowledge MCP, plus `.mcp.json.example`.
   - Reduce `.cursor/rules/conference-manager.mdc` to a pointer.
5. **D, CI convention.**
   - Add `reusable_container_verify.yml` and `reusable_container_publish.yml`.
   - Add the callers `child_cm_pull_request.yml` (its own change detection
     inside the child, and the gate job `pr-gate-cm-components`) and
     `child_cm_deploy.yml`.
   - Remove the `cm-*` entries from `get-changed-packages.sh` once no ADE
     workflow uses them.
   - Add the `github-actions` ecosystem to Dependabot.
   - Document the convention in `docs/standards/ci-workflows.md`.

## Pull request
Four PRs, in order (A + E, B, C, D). Each body uses
`.github/pull_request_template.md`. Branches follow
`component/user/type/task-name`, for example
`ade/jose/feat/cm-child-contract`.

## Risks
- **Required check rename.** Renaming the CM PR workflow can leave
  `pr-gate-cm-components` pending forever. Mitigation: the gate job keeps its
  name and always runs, even when nothing changed.
- **Composite actions in reusable workflows.** A local
  `./.github/actions/...` resolves against the caller's repository.
  Mitigation: reusable workflows reference actions as
  `infojasyrc/app-developer-experience/.github/actions/<x>@<ref>`.
- **Port rename.** Renaming `MS_PORT` can break local compose files and the
  webapp's `NEXT_PUBLIC_BASE_PATH`. Mitigation: `make launch` from the CM
  root before merging PR B.

## Acceptance criteria
- [ ] `make lint && make unit-tests` in `tools/ade-core` pass (coverage ≥ 80%)
- [ ] `make sync` in `tools/knowledge-mcp` rebuilds the index
- [ ] `appdevexp new service … --dry-run` from `conference-manager/` shows the standalone layout, `PROJECT_NAME=conference-manager` and a free `http_port`
- [ ] `compare_gaps` shows no new gaps per component; Django is listed under `documented_exceptions`
- [ ] `pr-gate-cm-components` runs and passes both when a component changed and when none did
- [ ] Every CM component passes `make lint`, `make unit-tests` and `make build-prod`

## Impacted consumers
- The branch ruleset (`ruleset.json`): the required check name is kept.
- Agents and Cursor rules that describe Conference Manager.
- `release.yml` and the other ADE workflows that call `get-changed-packages`.
