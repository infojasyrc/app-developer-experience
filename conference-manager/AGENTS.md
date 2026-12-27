# AGENTS.md: Conference Manager

Conference Manager is an **ADE child project**. Treat this folder
(`conference-manager/`) as the root of its own repository. ADE's conventions
reach you through the Knowledge MCP, not through copies in this file.

## Components

| Folder | Alias (branches, commits, PRs) | Stack |
|---|---|---|
| `backend/` | `cm-api` | NestJS REST API, MongoDB |
| `admin/` | `cm-admin` | Django admin, MongoDB |
| `webapp/` | `cm-webapp` | Next.js |
| `backend/` compose + `tools/`, `shared-services/` | `cm-tools` | Keycloak, Unleash, Prometheus, Grafana; the shared MongoDB |

Aliases are not folder names: translate `cm-api` to `backend/` before
editing.

## Before you work

1. Ask the Knowledge MCP for the rules (setup:
   [`.mcp.json.example`](.mcp.json.example) and
   [Knowledge MCP guide](../docs/KnowledgeMCP.md)):
   - `get_convention("container-first")`, `get_convention("makefile")`,
     `get_convention("ddd")`;
   - `get_convention("all")` lists every topic.
2. Read [`.ade/knowledge.yaml`](.ade/knowledge.yaml): the exceptions this
   child declares (Django admin, MongoDB), and what it inherits from its
   host repo.
3. Run `make help` at this root and in the component you touch. Make is the
   only entry point. Never run `npm`, `node`, `python` or `uv` on the host.

## Rules for this child

- **Declared exceptions are not bugs.** Do not rewrite the Django admin or
  move off MongoDB to match ADE templates. A new deviation needs its own
  entry in `.ade/knowledge.yaml`, with a reason, in the same PR.
- **New services come from ADE templates**, never written from scratch.
  Preview the plan first; `appdevexp` records the result in
  `.ade/answers.yaml`:

  ```bash
  make -C ../cli scaffold TARGET_DIR="$PWD" \
    ARGS="new service --template nestjs-rest@^0.3 --name <name> --dry-run"
  ```

- **A template gap is fixed in ADE, not only here.** Propose the template or
  convention change: an ADE PR, or a note in `.ade/proposals/`.
- **Keep the layers apart.** The admin, the API and the webapp keep their
  own responsibilities. Coverage is 80% minimum per component.
- **Commits and PRs** use the aliases above as scopes (`feat(cm-api): …`),
  and the host repository's PR template.
