# Replication Flow

Moab objects are zipped (without compression) and replicated to geographically diverse cloud endpoints. Large files are automatically split into parts (at 10 GB boundaries). The pipeline is Sidekiq-backed, with replication triggered by catalog ingestion and continuously audited on a scheduled basis.

## Flow Diagram

```mermaid
graph TD
    %% ── Entry Points ──────────────────────────────────────────────
    API["POST /v1/catalog\nPUT /v1/catalog/:id\nCatalogController"]
    Cron["Cron schedule\n(daily / weekly)"]
    Dashboard["Dashboard UI\n/replication_audit"]

    %% ── Ingestion path ────────────────────────────────────────────
    API --> MRS["MoabRecordService\n::Create / ::UpdateVersion"]
    MRS -->|"creates / updates"| POMR[("PreservedObject\nMoabRecord")]
    MRS -->|"enqueues"| RepJob

    %% ── Audit path ────────────────────────────────────────────────
    Cron --> AuditJob
    Dashboard --> AuditJob
    AuditJob["Audit::ReplicationAuditJob\nqueue: moab_replication_audit"]
    AuditJob --> PopZMV_A["populate_zipped_moab_versions!"]
    AuditJob --> AuditSvc_A["Replication::AuditService"]

    PopZMV_A -->|"creates if missing"| ZMV_DB[("ZippedMoabVersion\nstatus: created")]

    AuditSvc_A --> ZMVAuditSvc["Replication::ZippedMoabVersionAuditService\n(per ZippedMoabVersion × ZipEndpoint)"]
    ZMVAuditSvc -->|"all parts ok"| ZMV_OK_A(["ZMV status: ok"])
    ZMVAuditSvc -->|"size / checksum / count problem"| ZMV_FAIL_A(["ZMV status: failed"])
    ZMVAuditSvc -->|"created or incomplete ZMVs found"| RepJob

    AuditJob -->|"updates"| LastAudit[("preserved_object\n.last_archive_audit")]

    %% ── ReplicationJob ────────────────────────────────────────────
    RepJob["ReplicationJob\nqueue: replication\nSidekiq unique lock: 3 days"]
    RepJob --> PopZMV_R["populate_zipped_moab_versions!\n(one ZMV per version × endpoint)"]
    RepJob --> AuditSvc_R["Replication::AuditService"]
    RepJob --> RepVerSvc

    PopZMV_R -->|"creates if missing"| ZMV_DB
    AuditSvc_R --> ZMVAuditSvc

    %% ── ReplicateVersionService ───────────────────────────────────
    RepVerSvc["Replication::ReplicateVersionService\n(loops version 1 → current_version)"]
    RepVerSvc -->|"skip: MoabRecord not ok\nOR no created/incomplete ZMVs"| Noop["No-op"]

    RepVerSvc --> CreateZip["DruidVersionZip#create_zip!\nzip -r0X -s 10g\n(split at 10 GB)"]
    CreateZip --> ZipFiles["Local zip part files\n.zip  .z01  .z02 …\n+ .md5 sidecars"]

    ZipFiles --> LocalMd5Check["ZipPartsToZipFilesAuditService\nverify local MD5s match DB"]
    LocalMd5Check -->|"mismatch"| ZMV_FAIL_L(["ZMV status: failed"])

    ZipFiles --> PopParts["populate_zip_parts!\n(per 'created' ZMV)\nCreates ZipPart records\nsets ZMV → incomplete"]
    PopParts --> ZipPartDB[("ZipPart\nmd5 · size · suffix")]
    PopParts --> ZMV_INC(["ZMV status: incomplete"])

    %% ── ReplicateZipPartService ───────────────────────────────────
    ZMV_INC --> RepPartSvc["Replication::ReplicateZipPartService\n(per ZipPart per ZipEndpoint)"]

    RepPartSvc --> Exists{"Part already\non endpoint?"}
    Exists -->|"exists + MD5 matches"| SkipUpload["Skip upload"]
    Exists -->|"exists but MD5 mismatch"| ErrResult["Error result"]
    Exists -->|"not found"| Upload["AWS S3 SDK upload\n+ MD5 & size metadata"]

    Upload --> Endpoints[("Cloud Endpoints\nS3 East  ·  S3 West  ·  GCP  · …\nvia Replication::CloudProvider")]

    RepPartSvc --> AllOK{"All parts\nsucceeded?"}
    AllOK -->|"yes"| ZMV_OK2(["ZMV status: ok"])
    AllOK -->|"no"| ZMV_FAIL2(["ZMV status: failed"])

    ZMV_OK2 --> DorEvent["Dor::Event::Client\ntype: druid_version_replicated\n(per endpoint)"]
    ZMV_OK2 --> Cleanup["cleanup_zip_parts!\ndelete local zip files"]
    ZMV_FAIL2 --> Cleanup

    %% ── Results reporting ─────────────────────────────────────────
    RepPartSvc --> Reporter["ResultsReporter"]
    Reporter --> RailsLog["Rails Logger"]
    Reporter --> HB["Honeybadger"]
    Reporter --> DorEventSvc["DOR Event Service"]
```

---

## Step-by-Step Description

### 1. Trigger

Replication is triggered in two ways:

**Ingestion** — when preservation-robots calls `POST /v1/catalog` (new Moab) or `PUT /v1/catalog/:id` (new version), `MoabRecordService::Create` / `::UpdateVersion` creates or updates a `PreservedObject` + `MoabRecord`, then enqueues `ReplicationJob`.

**Audit** — a cron job (daily for load-spreading, weekly for TTL-expired objects) or the Dashboard UI queues `Audit::ReplicationAuditJob` for each `PreservedObject`. If the audit finds any `ZippedMoabVersion` records in `created` or `incomplete` status, it in turn enqueues `ReplicationJob`.

### 2. populate_zipped_moab_versions!

Both `ReplicationJob` and `Audit::ReplicationAuditJob` call this first. It creates one `ZippedMoabVersion` record (status: `created`) for every combination of *(version × ZipEndpoint)* that doesn't already exist in the database. This is the authoritative record for tracking whether a given version has been replicated to a given endpoint.

### 3. Audit (Replication::AuditService)

`Replication::AuditService` iterates every `ZipEndpoint` and for each `ZippedMoabVersion` calls `Replication::ZippedMoabVersionAuditService`, which checks:

| Check | Failure result |
|---|---|
| ZipParts exist in DB | `ZIP_PARTS_NOT_CREATED` |
| Total part size ≥ moab version size | `ZIP_PARTS_SIZE_INCONSISTENCY` |
| Part count in DB matches actual count | `ZIP_PARTS_COUNT_DIFFERS_FROM_ACTUAL` |
| Each part exists on endpoint with matching MD5 | `ZIP_PART_CHECKSUM_MISMATCH` / `ZIP_PART_NOT_FOUND` |

Audit results update the `ZippedMoabVersion` status (`ok`, `failed`, `incomplete`) and are reported via `ResultsReporter`.

### 4. Zip Creation (DruidVersionZip)

`Replication::ReplicateVersionService` skips a version if:
- The `MoabRecord` status is not `ok`, **or**
- There are no `ZippedMoabVersion` records in `created` or `incomplete` status

Otherwise it calls `DruidVersionZip#create_zip!`, which runs:
```
zip -r0X -s 10g <druid><version>.zip <version-directory>/
```
This produces `.zip` and optional `.z01`, `.z02`, … part files, each with a companion `.md5` sidecar. Split threshold is 10 GB.

### 5. Populate Zip Parts

For each `created` ZippedMoabVersion, `populate_zip_parts!` reads the local MD5 sidecars and creates a `ZipPart` record (md5, size, suffix) for each file, then transitions the ZMV to `incomplete`.

Before this, `ZipPartsToZipFilesAuditService` verifies that the local `.md5` files match what's already recorded in the DB (guards against re-used stale zip data).

### 6. Upload (Replication::ReplicateZipPartService)

For every `ZipPart` on every `incomplete` ZippedMoabVersion:

1. Check if the part already exists on the cloud endpoint with a matching MD5 → skip if so.
2. If MD5 mismatches an existing file → record an error (no overwrite).
3. Otherwise upload via the AWS S3 SDK (`TransferManager`), setting `checksum_md5` and `size` in S3 object metadata.

`Replication::CloudProvider` wraps the S3 SDK and supports any S3-compatible endpoint via the `endpoint_node` URL configured per `ZipEndpoint`.

### 7. Outcome

- **All parts succeed** → ZMV transitions to `ok`; a `druid_version_replicated` event is sent via `Dor::Event::Client` (includes endpoint name, version, and per-part S3 keys/MD5s).
- **Any part fails** → ZMV transitions to `failed` with error details.
- Local zip files are deleted (`cleanup_zip_parts!`) regardless of outcome.

---

## ZippedMoabVersion Status Transitions

```
created  ──► incomplete ──► ok
   ▲              │
   │   (reset if  │
   └── no parts   ▼
       on endpt) failed
```

| Status | Meaning |
|---|---|
| `created` | ZMV record exists; no ZipPart records yet |
| `incomplete` | ZipPart records created; upload in progress or incomplete |
| `ok` | All parts replicated successfully |
| `failed` | Size, checksum, or count mismatch detected |

---

## Scheduled Audit Jobs (config/schedule.rb)

| When | Job | Purpose |
|---|---|---|
| Daily @ 8 pm | `Audit::ReplicationAuditJob` (spread) | Distribute audit load across TTL window |
| Weekly (Wednesday) | `Audit::ReplicationAuditJob` (expired) | Re-audit objects past `archive_ttl` (90 days) |
| Hourly | Zip cache cleanup | Delete stale local zip files older than 7 days |
| Daily @ 1:15 am | Empty zip cache dirs | Remove empty zip cache directories |

---

## What Changed from the Previous Diagram

The previous wiki diagram reflected an older job-based architecture. The current code no longer uses:

- `ZipmakerJob`
- `DeliveryDispatcherJob`
- `S3EastDeliveryJob` / `S3WestDeliveryJob` / `IbmSouthDeliveryJob`
- `ResultsReporterJob`
- ActiveRecord `after_create` / `after_update` callbacks to trigger replication

These have been replaced by the consolidated `ReplicationJob` → `Replication::ReplicateVersionService` → `Replication::ReplicateZipPartService` pipeline described above.
