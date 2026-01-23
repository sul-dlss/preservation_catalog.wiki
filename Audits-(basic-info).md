Basic Information about audits
- Moab to Catalog (M2C) existence/version check
- Catalog to Moab (C2M) existence/version check
- Checksum Validation (CV)
- Replication audit (also known as Catalog to Archive (C2A))

## M2C aka Moab to Catalog

### What It Does

For each object encountered on a storage_root, performs Moab Validation (`moab-versioning` gem code confirming the Moab object is consistent with itself - has correct manifests and versions, etc.) and ensures the Preservation Catalog db has correct information for a Moab (e.g. which version), etc.

### What Triggers It

- cron job specified in `schedule.rb`; M2C is triggered for every Moab found on storage roots.
- can be triggered manually

## C2M aka Catalog to Moab

### What It Does

For each PreservedObject, ensures the prescat db has correct information for the Moab (e.g. which version) and also performs Moab Validation (`moab-versioning` gem code confirming the Moab object is consistent with itself - has correct manifests and versions, etc.).

### What Triggers It

- cron job specified in `schedule.rb`; C2M is triggered for every Moab found on storage roots.
- if CV is triggered, and Moab passes CV (does not have `invalid_checksum` status), then C2M will be triggered.
- can be triggered manually

## CV aka Checksum Validation

### What It Does

Fixity checking of the Moab. Parse all `manifestInventory.xml` and most recent `signatureCatalog.xml` for stored checksums and verify against computed checksums.

NOTE: if CV is triggered, and Moab passes CV (does not have `invalid_checksum` status), then C2M will be triggered.

### What Triggers It

- cron job specified in `schedule.rb`;  it looks for "expired" `last_checksum_validation` dates for CompleteMoabs and re-runs CV on them.
- can be triggered manually

## Replication audit

### What It Does

For a PreservedObject, for each ZippedMoabVersion (i.e., for each version and ZipEndpoint), checks that all parts of zip file (replicated Moab objects are zipped and split into parts as necessary) have been replicated. Sets the ZippedMoabVersion status based on what it finds.

If, after auditing, there are any ZippedMoabVersions that need to be replicated, initiates a `ReplicationJob`.

### What Triggers It

- cron job via `whenever` gem, see `config/schedule.rb`;  it looks for "expired" `last_archive_audit` dates for PreservedObjects and re-runs replication audit on them.
