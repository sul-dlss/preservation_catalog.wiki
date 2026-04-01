# Replication Errors

This page covers how to diagnose and remediate replication errors in PreservationCatalog. Replication tracks whether each version of a Moab has been zipped and uploaded to every cloud endpoint, recorded in the `ZippedMoabVersion` (ZMV) table.

---

## ZippedMoabVersion Statuses

| Status | Meaning |
|---|---|
| `created` | ZMV record exists but no `ZipPart` records have been created yet |
| `incomplete` | `ZipPart` records exist; upload is in progress or stalled |
| `ok` | All parts have been uploaded and verified on the endpoint |
| `failed` | An error was detected (checksum mismatch, size inconsistency, etc.) |

---

## Where to Look First

### Dashboard

| View | URL | Shows |
|---|---|---|
| Replication overview | `/dashboard/zipped_moab_versions` | Counts by status per endpoint |
| Active errors | `/dashboard/zipped_moab_versions/with_errors` | All ZMVs in `failed` status |
| Stuck replications | `/dashboard/zipped_moab_versions/stuck` | ZMVs in `created` or `incomplete` for > 1 week |
| In-progress | `/dashboard/zipped_moab_versions/incomplete` | ZMVs currently uploading |

`status_details` on each ZMV record contains the specific error message from the last audit.

### Honeybadger

All `failed`-status conditions trigger a Honeybadger alert with the druid, endpoint name, and error message. The weekly scheduled audit also posts a check-in to confirm it completed — a missing check-in means the audit job itself failed.

---

## Error Reference

### ZIP_PART_CHECKSUM_MISMATCH
**What it means:** A part exists on the cloud endpoint but its `checksum_md5` S3 metadata does not match the MD5 recorded in the `ZipPart` table. The file on S3 is corrupted or is a leftover from a previous failed attempt.

**ZMV status:** `failed`

**Remediation:** Purge the endpoint and re-queue replication (see [Purge and Retry](#purge-and-retry) below).

---

### ZIP_PART_NOT_FOUND
**What it means:** A `ZipPart` record exists in the DB but the corresponding file is not present on the cloud endpoint. This fires only when the ZMV is *not* already in `incomplete` status — during active replication, missing parts are reported as `ZIP_PARTS_NOT_ALL_REPLICATED` (a warning, not an error).

**ZMV status:** `incomplete`

**Remediation:** Purge the endpoint and re-queue replication (see [Purge and Retry](#purge-and-retry) below).

---

### ZIP_PARTS_NOT_CREATED
**What it means:** The ZMV has no `ZipPart` records and `zip_parts_count` is `nil`. The zip creation step ran but never populated parts — likely a job crash or zipping failure.

**ZMV status:** `created`

**Remediation:** Re-queue `ReplicationJob`:
```ruby
# Rails console
PreservedObject.find_by!(druid: 'ab123cd4567').then { |po| ReplicationJob.perform_later(po) }
```

---

### ZIP_PARTS_NOT_ALL_REPLICATED
**What it means:** Some parts are not yet on the endpoint while the ZMV is in `incomplete` status. This is an expected warning during active replication, not an error. If it persists for more than a week the ZMV will appear in the **Stuck** dashboard view.

**ZMV status:** `incomplete` (unchanged)

**Remediation:** Monitor. If stuck for > 1 week, check endpoint connectivity and re-queue `ReplicationJob`.

---

### ZIP_PARTS_SIZE_INCONSISTENCY
**What it means:** The sum of all `ZipPart` sizes in the DB is less than the actual Moab version size on disk. The zip was created with incomplete data.

**ZMV status:** `failed`

**Remediation:** Reset the ZMV to `created` so the zip is regenerated (see [Reset and Retry](#reset-and-retry) below).

---

### ZIP_PARTS_COUNT_DIFFERS_FROM_ACTUAL
**What it means:** The `zip_parts_count` field on the ZMV does not match the actual number of `ZipPart` rows in the database. Usually caused by orphaned records or a race condition during part creation.

**ZMV status:** `failed`

**Remediation:** Reset the ZMV to `created` so the zip is regenerated (see [Reset and Retry](#reset-and-retry) below).

---

### ZIP_PART_CHECKSUM_FILE_MISMATCH
**What it means:** The MD5 of a local zip part file on disk does not match what was recorded in the `ZipPart` table. Caught by `ZipPartsToZipFilesAuditService` before upload begins. The local zip is stale or corrupt.

**ZMV status:** `failed`

**Remediation:** Reset the ZMV to `created` so the zip is regenerated (see [Reset and Retry](#reset-and-retry) below).

---

## Diagnostic Commands

### Get a full replication report for a druid

```bash
RAILS_ENV=production bin/rake prescat:diagnose_replication[ab123cd4567]
```

Outputs a CSV with one row per `ZipPart`, including:
- druid, preserved object version, zipped moab version, endpoint
- zip part status, suffix, parts count, size, md5, id
- created at, updated at, s3 key
- whether the part was found on the endpoint and its S3 `checksum_md5` metadata

### Queue a replication audit for a single druid

```bash
RAILS_ENV=production bin/rake prescat:audit:replication_single[ab123cd4567]
```

Queues `Audit::ReplicationAuditJob` for the druid. Any issues are reported to Honeybadger.

### Check whether a local zip temp file exists

```bash
RAILS_ENV=production bin/rake prescat:check_temp_zip[ab123cd4567,1]
```

---

## Remediation Procedures

### Purge and Retry

Use this for `ZIP_PART_CHECKSUM_MISMATCH` or `ZIP_PART_NOT_FOUND`. Deletes all `failed` ZMV parts from the cloud endpoint and re-queues the replication audit.

**Step 1 — Dry run (confirm what will be deleted):**
```bash
RAILS_ENV=production bin/rake prescat:purge_zips[endpoint_name,ACCESS_KEY,SECRET_KEY]
```

**Step 2 — Execute (prompts for confirmation):**
```bash
RAILS_ENV=production bin/rake prescat:purge_zips[endpoint_name,ACCESS_KEY,SECRET_KEY,false]
```

The task deletes each `ZipPart`'s S3 object for every `failed` ZMV on the named endpoint, then automatically queues `Audit::ReplicationAuditJob` for each affected `PreservedObject`.

> Credentials: ops provides a time-limited access key + secret for the endpoint. The `endpoint_name` must match the value in the `zip_endpoints` table.

---

### Reset and Retry

Use this for `ZIP_PARTS_SIZE_INCONSISTENCY`, `ZIP_PARTS_COUNT_DIFFERS_FROM_ACTUAL`, or `ZIP_PART_CHECKSUM_FILE_MISMATCH`. Destroys the `ZipPart` records and resets the ZMV so a fresh zip is created.

```ruby
# Rails console — repeat per affected ZMV
zmv = ZippedMoabVersion.joins(:preserved_object, :zip_endpoint)
        .find_by(preserved_objects: { druid: 'ab123cd4567' },
                 zip_endpoints: { endpoint_name: 'endpoint_name' },
                 version: 1)

ActiveRecord::Base.transaction do
  zmv.zip_parts.destroy_all
  zmv.update!(status: 'created', status_details: 'manual reset')
end

ReplicationJob.perform_later(zmv.preserved_object)
```

---

### Sidekiq Automatic Retries

`ReplicationJob` uses a 3-day Sidekiq unique lock. Recent failures may self-resolve if the job is already queued for retry. Check the Sidekiq web UI at `/queues` before manually intervening.

---

## Audit Schedule

Replication audits run automatically on this schedule (from `config/schedule.rb`):

| When | Scope | Purpose |
|---|---|---|
| Daily @ 8 pm | Oldest-audited objects up to daily limit | Spread audit load across `archive_ttl` window |
| Weekly (Wednesday) | Objects with `last_archive_audit` older than 90 days | Catch anything past TTL |

`last_archive_audit` on `PreservedObject` is updated after each audit run.
