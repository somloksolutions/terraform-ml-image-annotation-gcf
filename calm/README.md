# CALM architecture model

This folder describes the solution in this repository as a
[FINOS CALM](https://calm.finos.org) (Common Architecture Language Model)
architecture, with its security controls mapped to
[FINOS Common Cloud Controls (CCC)](https://github.com/finos/common-cloud-controls) v2025.10.

| File | What it is |
| --- | --- |
| `architecture.json` | The CALM 1.3 architecture: 13 nodes, 16 relationships, 2 flows, 22 control mappings. |
| `controls/*.requirement.json` | One CALM control-requirement schema per CCC control used. Each pins the CCC control id and name and defines the `status`, `implementation` and `evidence` fields that every mapping fills in. |
| `url-mapping.json` | Maps the published `requirement-url` of each control to the local file, so the model validates offline and before this branch is merged. |

## Architecture

```mermaid
flowchart LR
  user([End user]) --> web[Web app<br/>React on Cloud Run]
  producer([Image producer]) --> in[(Input bucket)]
  web -- HTTPS --> http[annotate-http<br/>Cloud Function]
  http --> vision[Cloud Vision API]
  http --> in
  http --> out[(Annotations bucket)]
  in -- object.finalized --> ev[Eventarc / Pub/Sub]
  ev --> gcs[annotate_gcs<br/>Cloud Function]
  gcs --> in
  gcs --> vision
  gcs --> out
  code[(Function source bucket)] -.build.-> http
  code -.build.-> gcs
  http --> log[Cloud Logging]
  gcs --> log
```

Both functions run as the dedicated `gcf-sa` service account. The two flows in the
model are **Interactive image annotation** (web app to `annotate-http`) and
**Batch annotation on upload** (input bucket to `annotate_gcs`).

## CCC control mapping

Each control mapping records a `status`:
`implemented`, `partial`, `configurable` (met only when a Terraform variable is changed from its default) or `not-implemented`.

| CCC control | Applies to | Status |
| --- | --- | --- |
| CCC.Core.CN01 Encrypt Data for Transmission | frontend → annotate-http, both functions → Vision API | implemented |
| CCC.Core.CN02 Encrypt Data for Storage | all three buckets | implemented (Google-managed keys, no CMEK) |
| CCC.Core.CN04 Log All Access and Changes | Cloud Logging | partial (GCS Data Access audit logs not enabled) |
| CCC.Core.CN05 Prevent Access from Untrusted Entities | annotate-http | configurable (`gcf_require_http_authentication`, default `false` grants `allUsers`) |
| CCC.Core.CN06 Restrict Deployments to Trust Perimeter | Google Cloud project | implemented (single `var.region`) |
| CCC.Core.CN15 Enforce Transaction Rate Limits | annotate-http | partial (instance cap only) |
| CCC.IAM.CN04 Restrict Wildcard Usage in IAM Policies | gcf-sa | partial (predefined roles, but project-wide `storage.objectAdmin`) |
| CCC.ObjStor.CN02 Enforce Bucket-Level-Only Access | all three buckets | implemented (`uniform_bucket_level_access`) |
| CCC.ObjStor.CN05 Enable Versioning | input and annotations buckets | not-implemented |
| CCC.ObjStor.CN09 Block Public Access by Default | input and annotations buckets | partial (`public_access_prevention` not set) |
| CCC.SvlsComp.CN01 Private Endpoints for Serverless Functions | annotate_gcs / annotate-http | implemented / configurable (`gcf_http_ingress_type_index`, default `ALLOW_ALL`) |
| CCC.SvlsComp.CN02 Function Invocation Rate Limits | both functions | partial (`gcf_max_instance_count`) |

The `implementation` and `evidence` fields in `architecture.json` say exactly which
Terraform or source file each status comes from.

## Validate

Requires Node.js 20+.

```sh
npm install -g @finos/calm-cli
cd calm
calm validate -a architecture.json -u url-mapping.json --strict -f pretty
```

The validator checks the model against the CALM 1.3 meta-schema and checks every
control's inline `config` against its requirement schema in `controls/`.

## Keeping it current

When `infra/` changes (for example ingress, authentication, bucket settings or
IAM roles), update the matching node and its control `status` here, then
re-run the validation above.
