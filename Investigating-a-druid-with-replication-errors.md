_**NOTE: will need updates upon completion of https://github.com/sul-dlss/preservation_catalog/issues/1496, https://github.com/sul-dlss/preservation_catalog/issues/1530, and https://github.com/sul-dlss/preservation_catalog/issues/1535**_

If you are investigating whether an object is missing archive zips for any of its versions on any of the endpoints to which it should be replicated, you can use the following code to check:
* what `ZippedMoabVersions` and `ZipParts` exist for the druid
* what state they're in according to the catalog
* whether the cloud endpoints are in fact missing anything that's listed as `unreplicated`
  * most of the below is copypasta from https://github.com/sul-dlss/preservation_catalog/blob/808b74b7387e36d61fa24e737f95beabe1bc5db2/app/lib/preservation_catalog/s3/audit.rb#L23-L31 and https://github.com/sul-dlss/preservation_catalog/blob/808b74b7387e36d61fa24e737f95beabe1bc5db2/app/lib/preservation_catalog/ibm/audit.rb#L23-L31, but with the modification that `unreplicated` parts aren't skipped

If all parts are in fact replicated, you can:
* consider the issue resolved if the database reflects that
* update the database to fix the state on the parts incorrectly listed as `unreplicated`, and then consider the issue resolved.

If all parts are not replicated, you can re-push the object through replication using the instructions here:  https://github.com/sul-dlss/preservation_catalog/wiki/Fixing-an-Incomplete-Moab-Upload

### Code for investigating the state of things on the archive endpoints

```ruby
druid = 'bc123df4567'

cm = CompleteMoab.by_druid(druid).first
​
cm.zipped_moab_versions

# see https://github.com/sul-dlss/preservation_catalog/blob/master/db/README.md#view-the-zip-parts-for-a-given-druid
ZipPart.joins(zipped_moab_version: [{ complete_moab: [:preserved_object] }, :zip_endpoint]).where(preserved_objects: { druid: druid }).pluck(:druid, 'current_version AS highest_version', 'zipped_moab_versions.version AS zip_version', :endpoint_name, :status, :suffix, :parts_count, :size)
​
# returns e.g.
# [["bc123df4567", 1, 1, "aws_s3_west_2", "unreplicated", ".z01", 2, 10737418240],
#  ["bc123df4567", 1, 1, "aws_s3_west_2", "ok", ".zip", 2, 10667110264],
#  ["bc123df4567", 1, 1, "aws_s3_east_1", "ok", ".z01", 2, 10737418240],
#  ["bc123df4567", 1, 1, "aws_s3_east_1", "ok", ".zip", 2, 10667110264],
#  ["bc123df4567", 1, 1, "ibm_us_south", "ok", ".zip", 2, 10667110264],
#  ["bc123df4567", 1, 1, "ibm_us_south", "ok", ".z01", 2, 10737418240]]


MoabReplicationAuditJob.perform_now(cm) # doesn't check unreplicated parts, but will update status for anything thought to have been replicated at one point
​
cm.reload # can also confirm that last_archive_audit timestamp was updated


# if there are parts that are listed as `unreplicated`, and thus parts which need manual checking that the above audit job won't do, read on...
part_exist_check_version = N # substitute the version you want to check based on the zip_parts query above
endpoint_name = 'cloud_archive_endpoint' # substitute the endpoint you want to look at, based on the above query e.g. 'aws_s3_west_2'

zmv_on_ep_relation = cm.zipped_moab_versions.where(zip_endpoint: ZipEndpoint.where(endpoint_name: endpoint_name))
​
zmv_on_ep = zmv_on_ep_relation.find_by(version: part_exist_check_version)
​
audit_class = PreservationCatalog::Aws::Audit # or could be PreservationCatalog::Ibm::Audit, depending on endpoint type
zmv_on_ep_audit = audit_class.new(zmv_on_ep, AuditResults.new(druid, part_exist_check_version, cm.moab_storage_root, 'manual_cloud_archive_audit'))
​
zmv_on_ep_audit.send(:bucket)
​
zip_parts_s3_objects = zmv_on_ep.zip_parts.map { |part| zmv_on_ep_audit.send(:bucket).object(part.s3_key) }

zip_parts_s3_objects.each { |zpart| puts "Key = #{zpart.key} Found = #{zpart.exists?}" }
​```

### a couple other useful related scopes (which are used by the replication pipeline)

```ruby
ZipEndpoint.which_have_archive_copy(druid, version)
ZipEndpoint.which_need_archive_copy(druid, version)
```