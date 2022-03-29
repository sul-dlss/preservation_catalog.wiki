### **NOTE**: the code snippet below is deprecated in favor of `CatalogRemediator.prune_replication_failures` (or its rake task wrapper, `prune_failed_replication`).  this wiki entry needs to be updated in light of that.

If you discover failures in the endpoint delivery queues at https://preservation-catalog-prod-01.stanford.edu/resque/overview that are recent, you may be able to just retry them because the zip files are likely still on the file system.

If the failures are old though, you may need to delete and re-create zip parts and zipped moab versions in the database and then re-create them on the rails console. You can then simply remove the failed queue jobs for that druid since the work will be done.   

Currently there are three endpoints: ibm_us_south, us_east and us_west.  Sometimes you will find the same druid failed across all three, sometimes only one of the three.  The starting point is the same in all cases, but if it has failed in more than one, you can fix more than one endpoint at once.

Note that the commands below are run on the rails console, but for large batches, this will be inefficient since they are run one by one.  A more expedient approach could be coded that would automatically do the checks, guard against bad deletions, and perhaps even examine the queues directly to remove failed attempts that are no longer needed.  We could leverage the code that checks the queues for failed jobs shown in https://github.com/sul-dlss/preservation_catalog/wiki/Investigating-failed-Resque-Jobs to help with this.

See also https://github.com/sul-dlss/preservation_catalog/wiki/Investigating-a-druid-with-replication-errors for how to verify if parts have actually already been uploaded to the various endpoints

See also https://github.com/sul-dlss/preservation_catalog/issues/1643 for related previous attempts at fixing errors like this.

The basic approach is:
- find the failed druid and version in one of the `_delivery_failed` queues.
- load the `PreservedObject` from the database 
- load the `ZippedMoabVersion` for that object/version combo
- examine which endpoints have failed, maybe just the one queue you noticed the failure in, maybe more than one
- if *all* endpoints have failed, take path 1 to remediate them all
- if *not all* endpoints have failed, you have can take one of two paths:
-- path 2a: trust resque and remidate only those that show up in a specific queue
-- path 2b: trust the database and remediate any that shows as unreplicated in the database
- either way, remediation involves deleting the associated `ZippedMoabVersion` and `ZipParts` for each failed endpoint, and then recreating them 
- you then remove the failed jobs from the queue, as they will have been re-run automatically after you re-create them on the console

```ruby
##### SETUP

# get the appropriate endpoint for the queue showing the delivery failure (switch queue name to snake_case)
# endpoint names in the database are 'aws_s3_west_2', 'aws_s3_east_1', and 'ibm_us_south'
zip_endpoint = ZipEndpoint.find_by(endpoint_name:'ibm_us_south')

# set the druid and version shown in the queue
druid='vv097kh3938'
version = 1

##### START REMEDIATION

# get the object
po = PreservedObject.find_by(druid:druid)
po.current_version # information, this likely matches the version you set above

# get all of the ZippedMoabVersions for the all endpoints (some may be ok) and look at the status
# ifmore than one unreplicated means you will have to do this for more than one queue)
zmv = ZippedMoabVersion.by_druid(druid).where(version: version);
zp = ZipPart.where(zipped_moab_version: zmv);
zp.pluck(:status)

# PATH 1: everything unreplicated  
# if everything is unreplicated here, just destroy all the versions and parts 
# instead of only one endpoint as this will save you time...you will then need to clear the druid from all of the failed
# queues at the end too instead of just the one you started in

# SKIP PATH 2a and 2b and proceed to CONTINUE 

# if only some of the endpoints show unreplicated, then do them one by one by 

# PATH 2a: getting only the ZippedMoabVersions for the endpoint that shows the queue failure for the given endpoint
zmv = ZippedMoabVersion.by_druid(druid).where(version: version, zip_endpoint: zip_endpoint);
zp = ZipPart.where(zipped_moab_version: zmv);
zp.pluck(:status)
# if you get nothing here, you may have a mismatch between the actual failure and zip endpoint you specified above in setup

# PATH 2b: search the database by status to find unreplicated endpoints
# this will show you the endpoint names that failed and the status of all parts on those endpoints
eps = ZipPart.where(zipped_moab_version: zmv, status:'unreplicated').map{|zp| zp.zipped_moab_version.zip_endpoint.id}.uniq;
zmv = ZippedMoabVersion.by_druid(druid).where(version: version, zip_endpoint_id: eps);
zp = ZipPart.where(zipped_moab_version: zmv);
ZipPart.where(zipped_moab_version: zmv.reload, status:'unreplicated').map{|zp| zp.zipped_moab_version.zip_endpoint.endpoint_name}.uniq
zp.pluck(:status)

# verify the size of what you are about to delete (should be a small number, like one if you are doing one endpoint only)
puts "zp: #{zp.size} : zmv: #{zmv.size}";

# CONTINUE: after going through PATH 1 or PATH 2 to get the parts, now you can proceed
# destroy them all (note, cascading deletes don't work, so you need to delete the zip_parts before the zip_moab_versions)
zp.destroy_all;
zmv.destroy_all;

# now re-create the database entries, which should (a) create the zip file on the file system, 
# (b) create the necessary database rows, and (c) kick off new jobs in the queues to do the work
# this code is also smart enough to not recreate rows for already replicated endpoints
# NOTE: this will only work if the zip parts and zipped moab versions that were cleaned up were also entirely
# unreplicated.  in the case of a multipart zipped moab version where some parts were replicated to an endpoint,
# the parts for the partially replicated zip will need to be deleted by ops before they can be recreated and repushed
# by pres cat.
po.reload;
po.create_zipped_moab_versions!;

# and then check the status of endpoints you just remediate
# this may start out as empty, then show 'unreplicated' and then 'ok' after a few minutes, longer for big items
ZipPart.where(zipped_moab_version: zmv.reload).pluck(:status)

# once you see 'ok', go to failed resque delivery queue(s) and remove this druid - it does not need to be delivered anymore
# note that sometimes the status will never seem to go to 'ok' and you will get a brand new failure in the queue complaining
# that the MD5 file doesn't exist, just retry the job in resque, and it should work the second time
# you can then remove the extra failed job

### OTHER INTERESTING INFO

# This will show you if there are existing zip and md5 file in the /sdr-transfers; shouldn't matter either way
dvz = DruidVersionZip.new(druid, version, po.send(:moab_replication_storage_location));
puts File.exists?(dvz.file_path) # do the zip files exist already on the file system?
```