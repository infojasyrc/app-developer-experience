# CI workflows: ADE and child projects side by side

GitHub reads workflows only from the repository's root `.github/workflows/`.
ADE's own CI, the workflows ADE offers to child projects, and the callers of
the in-repo reference child (`conference-manager/`) all live there, so their
file names tell them apart.

## Convention

| File name | Owner | Trigger | Contents |
|---|---|---|---|
| `reusable_<what>.yml` | ADE | `workflow_call` only | Generic and parameterized (`working-directory`, image coordinates, …). No component names, no account IDs. A child in another repository calls it by `owner/repo/path@ref` |
| `child_<alias>_<lifecycle>.yml` | the child | `pull_request`, `push`, `workflow_dispatch` | A thin caller with no build logic: `uses:` a `reusable_*` workflow and passes the child's values. `<alias>` is the child's short name (`cm`), `<lifecycle>` is `pull_request`, `deploy`, … |
| anything else (`pull_request_backend.yml`, `release.yml`, …) | ADE | any | ADE's own CI for its templates and tools |

### Reusable workflows

| Workflow | Does | Key inputs |
|---|---|---|
| [`reusable_changed_paths.yml`](../../.github/workflows/reusable_changed_paths.yml) | Tells which components changed (pull request, push, or all on `workflow_dispatch`) | `filters`: one `name=path/prefix/` per line. Output `changed`: JSON `{name: bool}` |
| [`reusable_container_verify.yml`](../../.github/workflows/reusable_container_verify.yml) | `make build-dev` → `install-dependencies` → `lint` → `unit-tests` → `build-prod` | `working-directory`, `create-volumes`, `lint-continue-on-error` |
| [`reusable_container_publish.yml`](../../.github/workflows/reusable_container_publish.yml) | `make build-prod`, push to ECR, image size report, optional ECS deploy | `working-directory`, `ecr-repository`, `aws-region`, `deploy-ecs` and `ecs-*`; secret `aws-role-arn` |

Rules for `reusable_*`:
- Every step goes through the component's Makefile
  ([ADR 0001](../adr/0001-makefile-unified-cli-facade.md)).
- Reference composite actions as
  `infojasyrc/app-developer-experience/.github/actions/<action>@<ref>`,
  never `./.github/actions/<action>`. A local path resolves against the
  caller's checkout, which has no such folder when the child lives in another
  repository.
- A change to inputs, outputs or behavior is a contract change for every
  child. Until the `workflows-v1` tag exists (roadmap Phase 4), children in
  this repository call the local path, and composite actions point at `@main`.

### Child callers

```yaml
# child_<alias>_pull_request.yml, in a child that lives in its own repository
jobs:
  changes:
    uses: infojasyrc/app-developer-experience/.github/workflows/reusable_changed_paths.yml@workflows-v1
    with:
      filters: |
        orders-api=orders-api/
  orders-api-verify:
    needs: changes
    if: ${{ fromJSON(needs.changes.outputs.changed)['orders-api'] }}
    uses: infojasyrc/app-developer-experience/.github/workflows/reusable_container_verify.yml@workflows-v1
    with:
      working-directory: orders-api
```

Conference Manager is the reference:
[`child_cm_pull_request.yml`](../../.github/workflows/child_cm_pull_request.yml)
and [`child_cm_deploy.yml`](../../.github/workflows/child_cm_deploy.yml). It
lives in this repository, so it uses the local path
`./.github/workflows/reusable_*.yml` and notes the external form in a
comment.

## Required checks and gates

A caller whose result is a required status check (see
[pull-requests.md](./pull-requests.md#required-status-checks)) has no
`paths:` filter. It ends with an `if: always()` gate job whose `name` is the
required check. The gate fails if detection did not succeed, or if any
verify job failed or was cancelled; skipped verify jobs count as a pass.

Jobs that call a reusable workflow report checks as
`<caller job name> / <reusable job name>` (for example
`conference-api-verify / verify`). Require the gate, not those names.

## Dependabot

The `github-actions` ecosystem in `.github/dependabot.yml` bumps the actions
used by ADE workflows. Once released, it also bumps the `workflows-v1` refs in
a child's callers.
