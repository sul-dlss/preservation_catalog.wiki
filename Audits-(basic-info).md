Basic Information about audits
- Moab to Catalog (M2C) existence/version check
- Catalog to Moab (C2M) existence/version check
- Checksum Validation (CV)
- Replication audit (also known as Catalog to Archive (C2A))

## M2C aka Moab to Catalog

### What It Does

For each object encountered on a storage_root, performs Moab Validation (`moab-versioning` gem code confirming the Moab object has the expected manifests and version directory structure, etc.) and ensures the Preservation Catalog db has correct information for a Moab (e.g. which version), etc.

### What Triggers It

- cron job specified in `schedule.rb`; M2C is triggered for every Moab found on storage roots.
- can be triggered manually

## C2M aka Catalog to Moab

### What It Does

For each PreservedObject, ensures the prescat db has correct information for the Moab (e.g. which version) and also performs Moab Validation (`moab-versioning` gem code confirming the Moab object has the expected manifests and version directory structure, etc.).

### What Triggers It

- cron job specified in `schedule.rb`; C2M is triggered for every Moab found on storage roots.
- can be triggered manually

## CV aka Checksum Validation

### What It Does

Fixity checking of the Moab. Parse all `manifestInventory.xml` and most recent `signatureCatalog.xml` for stored checksums and verify against computed checksums. Record error results for issues such as mismatches between recorded and re-computed checksum values, files listed in a manifest which are not found on disk, files on disk which are not listed in the manifest, etc.

NOTE (except when using `Audit::ChecksumValidator` directly): If the Moab is not found, it will be marked as such in the DB.  If it is found and it passes checksum validation, it will be checked to see that the catalog's recorded version matches the version seen on disk.  (Similar to the checks done by C2M)

### What Triggers It

- cron job specified in `schedule.rb`;  it looks for "expired" `last_checksum_validation` dates for CompleteMoabs and re-runs CV on them.
- can be triggered manually
  - by calling `MoabRecord#validate_checksums!` (which queues `Audit::ChecksumValidationJob` for the Moab)
  - by synchronously running `Audit::ChecksumValidationService#validate_checksums` on a `MoabRecord` (can take quite a while for large objects).  This assumes the Moab is in the database.
  - by synchronously running `Audit::ChecksumValidator#validate` on a Moab directory (can take quite a while for large objects; consider using a `screen` session).  This does not assume the Moab is in the database, and will not update the database.  It is useful for fixity checking uncataloged Moabs, as when confirming validity for a copy retrieved from cloud archives.

## Replication audit

### What It Does

For a PreservedObject, for each `ZippedMoabVersion` (i.e., for each version and `ZipEndpoint`), checks that all parts of zip file (replicated Moab objects are zipped and split into parts as necessary) have been replicated. Sets the `ZippedMoabVersion` status based on what it finds.

If, after auditing, there are any `ZippedMoabVersions` that need to be replicated, initiates a `ReplicationJob`.

### What Triggers It

- cron job via `whenever` gem, see `config/schedule.rb`;  it looks for "expired" `last_archive_audit` dates for PreservedObjects and re-runs replication audit on them.
- can be triggered manually
  - by calling `PreservedObject#populate_zipped_moab_versions!`, which queues `ReplicationAuditJob`.
  - by calling `Replication::AuditService.call` synchronously.