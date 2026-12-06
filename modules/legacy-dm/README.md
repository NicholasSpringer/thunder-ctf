# Legacy Deployment Manager levels (not deployable)

These levels were written for the original Thunder CTF framework, which deployed
levels with Google Cloud Deployment Manager through `thunder.py`. Deployment
Manager is deprecated and that framework no longer runs. The files are kept here
as reference material for porting the levels to Terraform.

Terraform ignores this directory because the root `main.tf` does not reference it.

## Contents

| Directory | Contents |
|---|---|
| `framework/` | The old framework: Jinja/Deployment Manager templates (`templates/`), GCP helper code (`cloudhelpers/`), level seeds (`config/seeds.json`) and the hints-to-HTML doc generator (`levels.py`, `level-hints-template.jinja`) |
| `leastprivilege/` | Least Privilege levels `pd1`–`pd5`, `pr`, `ct1`–`ct4` and `roles` |
| `defender/` | Defender `intro` and `audit` levels. Partial Terraform ports exist in `modules/audit_intro`, `modules/auditLogging` and `modules/audit` |
| `community/template` | The example level that new levels were copied from |

Each level has a `<level>.py` (create/destroy logic), a `<level>.yaml` Deployment
Manager config that imports templates from `framework/templates/`, and usually
the Cloud Function source and `*.hints.html`. The published hint pages in `docs/`
are the current versions; the `*.hints.html` files here may be out of date.

## Paths in this code

The code still uses its original locations. When reading it, map:

- `core/framework/...` or `core.framework...` → `modules/legacy-dm/framework/...`
- `core/levels/<category>/<level>/...` → `modules/legacy-dm/<category>/<level>/...`

## Porting a level to Terraform

Use the existing ports in `modules/a1openbucket` … `modules/a6container` as a guide:

1. Create `modules/<level>/main.tf` (and `variables.tf`) with the resources from
   the level's `.yaml` and the `framework/templates/*.jinja` files it imports.
2. Move secret generation and start-file creation from `<level>.py` into
   `modules/<level>/<level>_provision.py`, run from a `null_resource` `local-exec`.
3. Add a `null_resource` that writes `config/<level>_active.txt` so
   `destroy-level.sh` can find the level.
4. Add a `module "<level>"` block to the root `main.tf`, then deploy with
   `./run-level.sh <level>`.

The complete pre-removal repository is preserved at the git tag
`before-deployment-manager-removal`.
