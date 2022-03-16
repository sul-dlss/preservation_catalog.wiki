## Possible Symptoms (it's possible only a subset will apply)

* There are entries in the delivery failure (`*_delivery_failed`, e.g. `s3_us_east_1_delivery_failed`).
  * The most common cause of this is a network blip when trying to reach the AWS or IBM S3 endpoint(s).
* A large Moab (>10GB) has only uploaded a portion of its archive files.
* `PartReplicationAuditJob` detects a problem with a replicated Moab (e.g. https://app.honeybadger.io/projects/54415/faults/64996758)
* The `Settings.zip_storage` volume (e.g. `sdr-transfers`) ran out of space during transfers/upload.
* The `parts_count` value of the uploaded segments is incorrect.

## Fix

### Easier fix (may not be possible)

First: if you see an alert about a delivery failure, you should first retry the failed delivery from the Resque web console, assuming the failure is less than 7 days old (threshold defined by `Settings.zip_cache_expiry_time`).  After `zip_cache_expiry_time`, the archive zip will have been automatically cleaned from the zip generation temp space (and retrying the delivery job won't re-create it, because zip creation is an earlier step in the replication pipeline).

If the replication is complete after successfully retrying the failed delivery attempt, you are done.  You can use the info here to help determine whether something was fully/successfully replicated: [[Investigating a druid with replication errors]]

If retrying failed delivery jobs is not an option for resolving the issue (either because the zip files have aged out of temp space, or because the issue stems at least in part from something other than failed delivery attempts), read on...

### More involved manual fix

1. Delete the `zip_parts` and `zipped_moab_versions` database records for failed/partial replication attempts.  _⚠️ Please use the rake task described below, since it has safeguards against overly broad deletions.  If you'd like to remediate in bulk from Rails console, please use the `CatalogRemediator` class method that the rake task wraps._
2. Delete any/all remaining pieces of the Moab's zip from `/sdr-transfers` (or where ever `Settings.zip_storage` points).
  - _can be done by dev or ops from any of pres cat prod worker boxes, i.e. any other than -01_
  - _can also just wait 7 days for the auto-cleanup to purge any remaining pieces - the rake task used below won't act on any ZMVs younger than `zip_cache_expiry_time` anyway._
3. Delete any/all pieces of the failed Moab-version upload that made it to an S3 endpoint from that one endpoint. _(ops task, delete access is restricted)_
4. Re-trigger the creation of any missing `zipped_moab_versions` and `zip_parts` once the above steps have been completed for a mis-replicated druid. _(dev task, see below)_

#### Example: using rake task to clean up for a druid where zip parts were never created

```sh
pres@preservation-catalog-prod-02:~/preservation_catalog/current$ RAILS_ENV=production bin/rake prescat:prune_failed_replication[bb001zc5754,9]
pruned zipped moab version 9 on aws_s3_west_2
pruned zipped moab version 9 on aws_s3_east_1
pruned zipped moab version 9 on ibm_us_south
```

#### Example: using rake task to clean up for a druid where zip parts were created

```sh
pres@preservation-catalog-prod-02:~/preservation_catalog/current$ RAILS_ENV=production bin/rake prescat:prune_failed_replication[zy046vr4617,1]
pruned zipped moab version 1 on ibm_us_south
```

You can pass along the above info to ops, e.g.: "Please delete the zip parts for version 1 of zy046vr4617 from ibm_us_south, if any exist."

#### Example: Triggering replication for a druid where partial replication problems have been cleaned up

**NOTE**: if there were any `zip_parts` records that were cleaned up for the druid version, confirm that any partial replication for the druid version has been cleaned up from S3.  The most common way this situation occurs is when a large (> 10 GB) druid ran into network issues on delivery attempts for some but not all zip parts, e.g. if the failure queues show entries for a `.z02` zip part but not for e.g. the `.zip` or `.z01` parts.

```ruby
[1] pry(main)> PreservedObject.find_by(druid: 'dc156hp0190').create_zipped_moab_versions!
```

The `create_zipped_moab_versions!` call forces PresCat to re-create any missing `zipped_moab_versions` for the druid, including anything that was cleaned up by the remediation described above.  This will also trigger the rest of the replication pipeline, causing fresh archive zips to be generated and pushed to the S3 endpoints (hence why any partial uploads must be cleaned up from S3 before that's done, since pres cat can't overwrite zip parts that've been uploaded to S3 already).
