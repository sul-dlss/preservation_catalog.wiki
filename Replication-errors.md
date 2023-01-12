### Overview
Each moab has multiple versions. A zip of each versions should be replicated to 3 endpoints. The zip for a version may be split into multiple parts depending on size.

### Diagnosis
Run `Audit::ReplicationSupport.zip_part_debug_info` using the rake task to get the replication state:
```
bin/rake prescat:diagnose_replication[bc123df4567]
# druid, current version, zipped moab version, endpoint, status, zip part suffix, parts count, size
 [["bc123df4567", 2, 1, "aws_s3_west_2", "ok", ".zip", 1, 10667110264],
  ["bc123df4567", 2, 1, "ibm_us_south", "ok", ".zip", 2, 10667110264],
  ["bc123df4567", 2, 1, "ibm_us_south", "ok", ".z01", 2, 10737418240],
  ["bc123df4567", 2, 2, "aws_s3_west_2", "unreplicated", ".z01", 2, 10737418240],
  ["bc123df4567", 2, 2, "aws_s3_west_2", "ok", ".zip", 2, 10667110264],
  ["bc123df4567", 2, 2, "aws_s3_east_1", "ok", ".z01", 2, 10737418240],
  ["bc123df4567", 2, 2, "aws_s3_east_1", "ok", ".zip", 2, 10667110264],
  ["bc123df4567", 2, 2, "ibm_us_south", "unreplicated", ".zip", 2, 10667110264],
  ["bc123df4567", 2, 2, "ibm_us_south", "unreplicated", ".z01", 2, 10737418240]]
```

* If for a given endpoint and version, all are "ok" then the replication is correct.
* If for a given endpoint and version, all are "unreplicated" then it is unreplicated for that endpoint and version.
* If for a given version, an endpoint is missing then it is "unreplicated" for that endpoint and version. (For example, "aws_s3_east_1" is missing for version 1 above.)
* If for a given endpoint and version, some are "ok" and some are "unreplicated" then it is partially replicated for that endpoint and version.

### Troubleshooting

#### Unreplicated
Run `Replication::FailureRemediator` using the rake task to prune the database and initiate replication:
```
bin/rake prescat:prune_failed_replication[bb001zc5754,9]
```

then backfill the pruned database records and initiate replication:
```
bin/rake prescat:backfill[bb001zc5754]
```

### Partially replicated
Partial replication can be completed if the zip file is still cached in temp space. (Cached zip files are deleted after 2 weeks.)

```
bin/rake prescat:check_temp_zip[bb001zc5754,9]
/sdr-transfers/gr/700/jh/5095/gr700jh5095.v0001.zip exists: true
```

If the zip file exists, the partial replication can be completed by following the "unreplicated" procedure above.

If the zip file exists:
1. Request that Ops delete the partially replicated zip parts from cloud storage.
2. Once deleted, run the "unreplicated" procedure above.
