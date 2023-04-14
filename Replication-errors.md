## Overview
Each moab has multiple versions. A zip of each versions should be replicated to 3 endpoints. The zip for a version may be split into multiple parts depending on size, meaning a single version could have multiple zip files.

## Diagnosis for a single druid
**Run `Audit::ReplicationSupport.zip_part_debug_info` using the rake task to get the replication state:**
```
RAILS_ENV=production bin/rake prescat:diagnose_replication[dn073hg2651]
```

* **If for a given endpoint and version, all are "ok" then the replication is correct.**
```
druid,preserved object version,zipped moab version,endpoint,zip part status,zip part suffix,zipped moab parts count,zip part size,zip part created at,zip part updated at,zip part s3 key,zip part endpoint status
dn073hg2651,1,1,aws_s3_east_1,ok,.zip,1,26567,2023-01-12 21:10:44 UTC,2023-01-12 21:10:44 UTC,dn/073/hg/2651/dn073hg2651.v0001.zip,found at endpoint
dn073hg2651,1,1,aws_s3_west_2,ok,.zip,1,26567,2023-01-12 21:10:44 UTC,2023-01-12 21:10:44 UTC,dn/073/hg/2651/dn073hg2651.v0001.zip,found at endpoint
dn073hg2651,1,1,ibm_us_south,ok,.zip,1,26567,2023-01-12 21:10:44 UTC,2023-01-12 21:10:44 UTC,dn/073/hg/2651/dn073hg2651.v0001.zip,found at endpoint
```

* **If for a given endpoint and version, all or some are "unreplicated" then it is unreplicated for that endpoint and version.**
```
druid,preserved object version,zipped moab version,endpoint,zip part status,zip part suffix,zipped moab parts count,zip part size,zip part created at,zip part updated at,zip part s3 key,zip part endpoint status
dn073hg2651,1,1,aws_s3_east_1,unreplicated,.zip,1,26567,2023-01-12 21:10:44 UTC,2023-01-12 21:10:44 UTC,dn/073/hg/2651/dn073hg2651.v0001.zip,not found at endpoint
dn073hg2651,1,1,aws_s3_west_2,ok,.zip,1,26567,2023-01-12 21:10:44 UTC,2023-01-12 21:10:44 UTC,dn/073/hg/2651/dn073hg2651.v0001.zip,found at endpoint
dn073hg2651,1,1,ibm_us_south,unreplicated,.zip,1,26567,2023-01-12 21:10:44 UTC,2023-01-12 21:10:44 UTC,dn/073/hg/2651/dn073hg2651.v0001.zip,found at endpoint
```

* **If for a given version, an endpoint is missing then it is "unreplicated" for that endpoint and version.**
```
druid,preserved object version,zipped moab version,endpoint,zip part status,zip part suffix,zipped moab parts count,zip part size,zip part created at,zip part updated at,zip part s3 key,zip part endpoint status
dn073hg2651,1,1,aws_s3_east_1,ok,.zip,1,26567,2023-01-12 21:10:44 UTC,2023-01-12 21:10:44 UTC,dn/073/hg/2651/dn073hg2651.v0001.zip,found at endpoint
dn073hg2651,1,1,ibm_us_south,ok,.zip,1,26567,2023-01-12 21:10:44 UTC,2023-01-12 21:10:44 UTC,dn/073/hg/2651/dn073hg2651.v0001.zip,found at endpoint
```

* **Sometimes the problem may resolve on its own. To verify this:** 

Re-run `diagnose_replication`:
```
RAILS_ENV=production bin/rake prescat:diagnose_replication[dn073hg2651]
```

OR

Run a Moab Replication Audit (which will report issues to Honeybadger):
```
RAILS_ENV=production bin/rake prescat:audit:replication_single[fd812vz8360]
```

## Diagnosis for a list of Druids
Diagnosis can also be performed in bulk from the Rails console using a list of druids. The following gets debug info for unreplicated zip parts:
```
druids = ZipPart.unreplicated.joins(zipped_moab_version: :preserved_object).pluck(:druid).uniq
debug_infos = Audit::ReplicationSupport.zip_part_debug_info(druids)
# Wait for it ...
CSV.open('debug_info.csv', 'wb') {|csv| debug_infos.each {|debug_info| csv << debug_info }}
```

The column names are not provided; the list below is from [app/services/audit/replication_support.rb](https://github.com/sul-dlss/preservation_catalog/blob/main/app/services/audit/replication_support.rb#L63-L77)

- druid
- current_version
- zipped_moab_version.version
- endpoint_name
- zip_part.status
- zip_part.suffix (anything other than `.zip` implies it is a multi-part zip and the parts include .zip)
- zip_part.parts_count (number of parts to the zip)
- zip_part.size
- zip_part.md5
- zip_part.id
- zip_part.created_at
- zip_part.updated_at
- zip_part.s3_key
- 'found at endpoint' OR 'not found at endpoint'
- s3_part.metadata['checksum_md5']


## Troubleshooting
1. If any of the zip parts are unreplicated but found at the zip endpoint, then request that Ops delete the zips. (Only Ops has permissions to delete. Request deletes by filing an Ops ticket, providing the relevant lines from `zip_part_debug_info`.)
2. Run `Replication::FailureRemediator` using the rake task to prune the database:
```
RAILS_ENV=production bin/rake prescat:prune_failed_replication[bb001zc5754,9]
```

By default, this task does not prune any recent ZippedMoabVersions to avoid deleting records which may have jobs currently in process. To override this:
```
RAILS_ENV=production bin/rake prescat:prune_failed_replication[bb001zc5754,9,true]
```

3. Backfill the pruned database records and initiate replication:
```
RAILS_ENV=production bin/rake prescat:backfill[bb001zc5754]
```
Replication jobs may take some amount of time to complete.