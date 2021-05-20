# About "PresCat"

* [[ActiveRecord and Replication intro]]
* [[Notes from Preservation Catalog knowledge transfer]]
* [[2018 Work Cycle Documentation]]

# Remediation

## Async Job failures
* [[Investigating failed Resque Jobs]] -- Info for programmatically examining failures in general, and for cleaning up after `ZipmakerJob` failures in particular (the `zipmaker_failed` queue -- successful zip creation is necessary for replication, since that's what we archive to the cloud).

### Cloud Replication/Delivery -- Useful for looking into failures listed in the `*_delivery_failed` queues (e.g. `s3_us_west_2_delivery_failed`) and the `zip_endpoint_events_failed` queue
* [[Investigating a druid with replication errors]]
* [[Cleaning up delivery failures]]
* [[Fixing an Incomplete Moab Upload]] -- Useful when a multi-part (> 10 GB) zip file for a Moab version has been partially uploaded to one or more of the cloud endpoints.  Useful when investigating Honeybadger alerts such as `PartReplicationAuditJob(druid:md400hh2573, ibm_us_south) 1 on ibm_us_south: not all ZippedMoabVersion parts are replicated yet`.
* [[Fixing a stuck Moab]] _a bit old/specific, but useful example_

## Moabs In On Prem Storage Roots
* [[A Moab Has Moved]]

# Tech/Architecture

* [[Adding a new cloud provider]]
* [[Architecture Review]]
* [[Deleting a Moab from PresCat]]
* [DevOps documentation](https://github.com/sul-dlss/DevOpsDocs/tree/master/projects/preservation/preservation_catalog)
* [[Extracting segmented zipfiles]]
* [[Useful SQL Queries]]
* [[Validation Results: reporting and tracking]]
* [[Validations for Moabs]]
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