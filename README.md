# registry-docker-images

Manual **workflow_dispatch** builds for variant registry images, aligned with
[registry-platform](https://github.com/openg2p/registry-platform) `docker/`.

## Staff API (variant, e.g. farmer)

**New model:** platform image `openg2p/openg2p-registry-staff-api` already
includes core, `openg2p-registry-staff-api`, **fastapi-common**, **iam-core**
(from `openg2p/iam`), **notification connector**, and the reference extension.
It does **not** use `openg2p-fastapi-auth`.

Variant images only `pip install` the domain extension and set
`REGISTRY_EXTENSION_MODULE` (same as `farmer-registry/docker/staff-api/Dockerfile`).

Workflow: **OpenG2P Registry Staff API Dockers** (`.github/workflows/docker-build-registry-staff-api.yml`)

| Input | Purpose |
|-------|---------|
| `source_branch` | Variant repo checkout (`openg2p/farmer-registry@develop`) |
| `rp_version` | Tag of `openg2p/openg2p-registry-staff-api:<rp_version>` base image |
| `registry_extension_module` | e.g. `openg2p_registry_farmer_extension` |
| `extension_path` | Folder at repo root, e.g. `farmer-extension` |
| `image` | Tag to push |

Dockerfile: `openg2p-registry-staff-api/Dockerfile.api`

## Staff UI

Checks out **registry-platform** and builds `ui/staff-ui` (not `staff-portal-ui`).

Workflow: **OpenG2P Registry Staff UI Dockers**

Default context: `app/ui/staff-ui` after checkout of `registry-platform`.