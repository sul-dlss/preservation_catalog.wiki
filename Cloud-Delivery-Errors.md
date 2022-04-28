# Cloud Delivery Errors

Currently there are three endpoints: ibm_us_south, us_east and us_west.  Sometimes you will find the same druid failed across all three, sometimes only one of the three.  The starting point is the same in all cases, but if it has failed in more than one, you can fix more than one endpoint at once.

## Zip Files Are Still On File System: Retry with Resque GUI

If there are recent failures in the endpoint delivery queues at https://preservation-catalog-web-prod-01.stanford.edu/resque/failed (hint: the queues have delivery in their names), retry them.  

"Recent" enough: the zip files to be replicated are still available on the preservation catalog file system.

There is no harm in retrying to see if it works.

### How to retry:

1. Visit https://preservation-catalog-web-prod-01.stanford.edu/resque/failed
2. Click on the appropriate Failed queue
3. Retry the job via Resque GUI
4. Remove the failure you just retried from the failure queue in the Resque GUI- it will appear again if it fails again.
5. Resolve the HoneyBadger error -- it will appear again if it fails again.

## Zip Files Are No Longer On File System

You may need to:
- delete zip parts and zipped moab versions in the database - see rake task  `prune_failed_replication`
- re-create zip parts and zipped moab versions in the database (the delivery jobs will find these automatically)
- remove the failed queue jobs for the druid in https://preservation-catalog-web-prod-01.stanford.edu/resque/failed

Ask John for help. Update this wiki.

More information in other wiki entries:
* [[Investigating a druid with replication errors]]
* [[Cleaning up delivery failures]]
* [[Fixing an Incomplete Moab Upload]] -- for large (>10 GB) Moab versions split into multiple `ZipPart`s
* [[Fixing a stuck Moab]] _a bit old/specific, but useful example_
