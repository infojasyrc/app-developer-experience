# DevOps

## Pipelines

- child_cm_pull_request.yml: will verify lint/unit-tests for conference manager components (child caller of `reusable_container_verify.yml`)
- pull_request_cm_infrastructure.yml: will verify lint/plan for conference manager infrastructure
- pull_request_backend: will verify lint/unit-tests for backend templates
- child_cm_deploy.yml: will build, deploy and trace container images to aws (child caller of `reusable_container_publish.yml`)
- reusable_*.yml: ADE workflows offered to child projects (`workflow_call`); naming convention in [ci-workflows.md](./standards/ci-workflows.md)
- validate_commits: will verify using conventional commits