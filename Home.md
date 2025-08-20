# Preservation Catalog

## Troubleshooting

#### Moab auditing symptoms

* [Invalid checksum](Moab-Audit-Failures)
* [Deposit bag was missing HB alert](Deposit-bag-was-missing)

#### Replication symptoms
* [Aws:S3:Errors::BadRequest](Replication-errors)
* [Aws:S3:Errors::Http500Error](Replication-errors)
* [Aws:S3:Errors::InternalError](Replication-errors)
* [Aws:S3:MultipartUploadError](Replication-errors)
* [PartReplicationAuditJob(druid:xxx, [cloud]) 1 on [cloud]: not all ZippedMoabVersion parts are replicated yet](Replication-errors)
* [ZipmakerJob repeatedly failing](ZipmakerJob-failures)
  * also applies to [ActiveRecord::RecordInvalid in Replication::DeliveryDispatcherJob#perform](https://app.honeybadger.io/projects/54415/faults/120898625) -- `Validation failed: Parts count must be greater than 0` (see also https://github.com/sul-dlss/preservation_catalog/issues/2435)
* [WARNING: S3 location already has content. Perhaps a failed replication was pruned from the database, but was not removed from the cloud. If so, prune this content from the database again...](S3-location-already-has-content.-Perhaps-a-failed-replication-was-pruned-from-the-database,-but-was-not-removed-from-the-cloud.-If-so,-prune-this-content-from-the-database-again...)

#### Other
* [Errno::EACCES: Permission denied @ rb_file_s_size](Ceph-Errors)
* [Problem with Moab validation run …”](Validate-moab-step-fails-during-preservationIngestWF) from failed validate-moab workflow step
* [Long job queues](Job-queues)

## Other Resources

See sidebar for wiki pages, and also:

* [README](https://github.com/sul-dlss/preservation_catalog/blob/main/README.md)
* [DevOpsDocs](https://github.com/sul-dlss/DevOpsDocs/tree/master/projects/preservation)
* [PresCat Dashboard](https://preservation-catalog-web-prod-01.stanford.edu/dashboard)
* [Sidekiq Dashboard](https://preservation-catalog-web-prod-01.stanford.edu/queues)
