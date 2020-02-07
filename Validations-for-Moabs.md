## M2C aka Moab to Catalog

### What It Does

### What Triggers It

- cron job via `whenever` gem, see `config/schedule.rb`; M2C is triggered for every Moab found on storage roots.
- can be triggered manually: https://github.com/sul-dlss/preservation_catalog/#moab-to-catalog-m2c-existenceversion-check

## C2M aka Catalog to Moab

### What It Does

NOTE: if CV is triggered, and Moab passes CV (does not have `invalid_checksum` status), then C2M will be triggered.

### What Triggers It

- can be triggered manually: https://github.com/sul-dlss/preservation_catalog/#catalog-to-moab-c2m-existenceversion-check

## CV aka Checksum Validation

### What It Does

Fixity checking of the Moab.

NOTE: if CV is triggered, and Moab passes CV (does not have `invalid_checksum` status), then C2M will be triggered.

### What Triggers It

- cron job via `whenever` gem, see config/schedule.rb;  it looks for "expired" `last_checksum_validation` dates for CompleteMoabs and re-runs CV on them.
- can be triggered manually: https://github.com/sul-dlss/preservation_catalog/#checksum-validation-cv

## Inter-relationships

