# `.ade/`: Conference Manager as an ADE child project

Conference Manager lives in the ADE monorepo, but it behaves as a **child
project**: it consumes ADE the way an outside repository would. This folder
is its contract with ADE. A new child copies this layout.

| File | What it is | Written by |
|---|---|---|
| `knowledge.yaml` | Local knowledge: sources the child contributes, declared exceptions to org rules, conventions inherited from the host repo | Humans, by PR |
| `answers.yaml` | Receipt of every artifact generated from an ADE template (template, version, source, parameters, features) | `appdevexp new`. Do not hand-edit it |
| `proposals/` | Candidate standards for the org (`<date>-<slug>.md`) | `appdevexp propose` (Phase 6) or humans |

`answers.yaml` does not exist yet. The current components (`backend/`,
`webapp/`, `admin/`, `shared-services/`) were not generated from a
template, so no receipt is invented for them. It appears with the first
service scaffolded into this child:

```bash
# from conference-manager/ (the child's root)
make -C ../cli scaffold TARGET_DIR="$PWD" \
  ARGS="new service --template nestjs-rest@^0.3 --name <name> --dry-run"
```

Without `nx.json` here, `appdevexp` uses the standalone layout
(`./<name>`). It reads `PROJECT_NAME`, `PLATFORM` and `CONTAINER_RUNTIME`
from `.env.public`, and picks an `HTTP_PORT` that no component uses.

Guides: [Adopting ADE](../../docs/AdoptingADE.md) ·
[Knowledge MCP](../../docs/KnowledgeMCP.md).
