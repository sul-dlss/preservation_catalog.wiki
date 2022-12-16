# About "PresCat"

* [[ActiveRecord and Replication intro]]
* [[Notes from Preservation Catalog knowledge transfer]]
* [[2018 Work Cycle Documentation]]

# Troubleshooting
* [Aws:S3:Errors::BadRequest](Cloud-Delivery-Errors)
* [Aws:S3:Errors::Http500Error](Cloud-Delivery-Errors)
* [Aws:S3:Errors::InternalError](Cloud-Delivery-Errors)
* [Aws:S3:MultipartUploadError](Cloud-Delivery-Errors)
* [Errno::EACCES: Permission denied @ rb_file_s_size](Ceph-Errors)
* [PartReplicationAuditJob(druid:xxx, [cloud]) 1 on [cloud]: not all ZippedMoabVersion parts are replicated yet](Investigating-a-druid-with-replication-errors)
* [zip size (0) is smaller than the moab version size](ZipmakerJob-failures)
* [Preservation storage IO may be having problems](https://github.com/sul-dlss/preservation_catalog/wiki/IO-against-Ceph-backed-preservation-storage-is-hanging-indefinitely-(steps-to-address-IO-problems,-and-follow-on-cleanup))

# Remediation

* [[Audit Failures (Checksum Validation, etc)]]
* [[validate moab step fails during preservationIngestWF]]

#### Async Job failures
* [[Investigating failed Resque Jobs]] -- programmatically examining failures in general, cleaning up `zipmaker_failed` queue in particular
* [[Error reading file content or metadata from Ceph backed storage roots]] -- the cause of many a `zipmaker_failed` entry

##### Cloud Replication -- `*_delivery_failed` queues, `zip_endpoint_events_failed` queue, HB alerts like `PartReplicationAuditJob(druid:bc123df4567, ibm_us_south) 1 on ibm_us_south: not all ZippedMoabVersion parts are replicated yet`
* [[Investigating a druid with replication errors]]
* [[Cleaning up delivery failures]]
* [[Fixing an Incomplete Moab Upload]] -- for large (>10 GB) Moab versions split into multiple `ZipPart`s
* [[Fixing a stuck Moab]] _a bit old/specific, but useful example_

#### Moabs In On Prem Storage Roots
* [[A Moab Has Moved]]

# Tech/Architecture

* [[Adding a new cloud provider]]
* [[Architecture Review]]
* [[Audits (basic info)]]
* [[Audits (how to run as needed)]]
* [Audit results](https://github.com/sul-dlss/preservation_catalog/wiki/Validation-Results%3A-reporting-and-tracking) - old but still useful?
* [[DB Migration Checklist]]
* [[Deleting a Moab from PresCat]]
* [DevOps documentation](https://github.com/sul-dlss/DevOpsDocs/tree/master/projects/preservation/preservation_catalog)
* [[Extracting segmented zipfiles]]
* [[Moving a Moab]]
* [[Useful SQL Queries]]
* [[Validation Results: reporting and tracking]] - old but still useful?
* [[Zip Creation]]
* [[Zip Storage Cache Cleaning]]

### AWS

* [[AWS credentials, S3 configuration]]
* [[S3 Deletions, Updates]]

### Statistics

* [[SQL queries for stats]]
* [[Stats]]
* [[Stats Seeding]]

### Storage Migration

* [[Storage Migration - Additional Information]]
