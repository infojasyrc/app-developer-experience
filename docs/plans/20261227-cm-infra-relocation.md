# Plan: move Conference Manager's AWS infrastructure into the child

## Goal
Move Conference Manager's own infrastructure from `cloud/terraform/aws` to
`conference-manager/infra/terraform/aws/`. ADE keeps only generic,
reusable Terraform modules. Follow-up to
[`20261227-cm-child-reference.md`](./20261227-cm-child-reference.md), where
infra was out of scope.

## Scope
- Affected component(s): `cloud` (aws), `conference-manager`, `.github`
  (infra workflows).
- Files to touch (estimate):
  - **Specific to CM** (moved into the child):
    - in `cloud/terraform/aws/`: `main.tf`, `variables.tf`,
      `terraform.tfvars`, `backend.conf`, `container_definitions.json.tpl`,
      `.env.secrets.example`, `secrets.auto.tfvars.example`;
    - `makefiles/aws-ecr.mk` (`PREFIX_REPO_NAME=conference-manager`) and
      `makefiles/aws-secrets.mk` (MongoDB, Keycloak, Grafana, Unleash);
  - **Generic** (stay in ADE): `module/*`, the base `iam/`.
  - **Workflows:** `deploy_cm_infrastructure.yml`,
    `destroy_cm_infrastructure.yml`, `pull_request_cm_infrastructure.yml`.
- Out of scope (explicit):
  - Any `terraform apply` or `terraform destroy`, and the bootstrap `.mk`
    targets. Each needs an explicit human go-ahead in the same turn
    (`CLAUDE.md`).
  - Azure (`cloud/terraform/azure`).

## Contract / interface
- **The child's root module** is `conference-manager/infra/terraform/aws/`.
  - It has its own `Makefile`: host Terraform through Make
    ([ADR 0001](../adr/0001-makefile-unified-cli-facade.md)).
  - It consumes ADE modules as
    `source = "git::https://github.com/infojasyrc/app-developer-experience.git//cloud/terraform/aws/module/<m>?ref=<tag>"`.
    While it stays in the monorepo, a relative path is allowed, with the
    equivalent ref noted in a comment.
- **ADE's `cloud/terraform/aws`** becomes a template:
  - example tfvars only;
  - no account IDs or CM names (today `terraform.tfvars` holds the account
    id and the CM ECR repositories).

## Implementation steps
1. **Inventory.** Classify every file as generic or specific to CM: the
   `infra-planner` agent writes `INFRA_PLAN.md` for human review.
2. **Child root module.** The `infra-developer` agent moves the CM-specific
   files to `conference-manager/infra/terraform/aws/` and adds the
   `Makefile`.
3. **State without loss.**
   - Keep the same bucket and key in `backend.conf`, and run
     `terraform init -reconfigure`.
   - If resource addresses change, add `moved {}` blocks.
4. **Generic ADE template.** Replace `cloud/terraform/aws/terraform.tfvars`
   with a `.example` that has no account ID or CM names.
5. **CI.**
   - Rename the infra workflows to
     `child_cm_infra_{pull_request,deploy,destroy}.yml`, with
     `paths: conference-manager/infra/**`.
   - Make them call new `reusable_terraform_{plan,apply}.yml`
     (CI convention in `docs/standards/ci-workflows.md`).
   - Keep the `DEV` environment and its manual approval.
6. Declare the relocated infra in `conference-manager/.ade/knowledge.yaml`
   if it deviates from ADE's IaC conventions.

## Pull request
One PR, `infra(aws): move conference manager root module into the child`.
The body uses `.github/pull_request_template.md` (Cloud: aws; Conference
Manager; type: Infrastructure). Branch: `aws/jose/infra/cm-infra-relocation`.

## Risks
- **Moving state, or a resource address change, plans a destroy and
  create.** Mitigation: `moved {}` blocks, and the exit criterion is a plan
  with no changes.
- **Workflow path filters stop matching, and infra changes skip CI.**
  Mitigation: verify the renamed PR workflow on the migration PR itself.
- **Bootstrap `.mk` files (OIDC, IAM) are referenced by relative path.**
  Mitigation: grep for `makefiles/` includes before moving them.

## Acceptance criteria
- [ ] `make -C conference-manager/infra/terraform/aws plan` reports **No changes**
- [ ] The renamed infra PR workflow is green
- [ ] `cloud/terraform/aws` holds no account ID or Conference Manager names
- [ ] The first deploy after the move is started by a human

## Impacted consumers
- `deploy_cm_infrastructure.yml`, `destroy_cm_infrastructure.yml` and
  `pull_request_cm_infrastructure.yml`.
- `child_cm_deploy.yml` (ECR repository names).
- `cloud/terraform/aws/README.md` and `docs/` diagrams.
