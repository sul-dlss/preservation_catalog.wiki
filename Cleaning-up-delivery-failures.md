If you discover failures in the delivery queues, you may need to delete and re-create zip parts and re-kick off the jobs.  See also https://github.com/sul-dlss/preservation_catalog/issues/1643

```
druid='vv097kh3938'

p = PreservedObject.find_by(druid:druid)
dvz = DruidVersionZip.new(druid, p.current_version, p.send(:moab_replication_storage_location))
puts File.exists?(dvz.file_path) # do the zip files exist already?
# note: may need to delete the existing zip and md5 file in the /sdr-transfers if it exists using the dvz.send('cleanup_zip_parts!')

#dvz.find_or_create_zip!  # if you need to recreate the zip file for some reason, but don't think this should be needed specifically since it is taken care of by other processes below

# specify the specific version you want to operate on (likely p.current_version)
version = 1

# get the appropriate endpoint for the queue showing the delivery failure and use it below (switch queue name to rails like snake_case)
zip_endpoint_id = ZipEndpoint.which_need_archive_copy(druid, version) # using the code path that should tell us?
zip_endpoint_id = ZipEndpoint.find_by(endpoint_name:'ibm_us_south') # manually by passing in an endpoint name

# get the unreplicated zip_parts
p.zipped_moab_versions.joins(:zip_parts).where(version: version, zip_endpoint_id: zip_endpoint_id, zip_parts: {status:'unreplicated'})

# destroy these zip parts if neeed
p.zipped_moab_versions.joins(:zip_parts).where(version: version, zip_endpoint_id: zip_endpoint_id, zip_parts: {status:'unreplicated'}).first.zip_parts.destroy_all

# now destroy the corresponding zipped_moab_version
p.zipped_moab_versions.where(version: version, zip_endpoint_id: zip_endpoint_id).first.destroy

# now re-created the zipped moab version and let it queue the jobs
p.create_zipped_moab_versions!

# queue the ZipmakerJob manually (done as part of the zipped_moab_versions! if everything in the database is consistent)
ZipmakerJob.perform_later(druid, version, p.send(:moab_replication_storage_location))
```

Todo:

- [ ] vv097kh3938 may be in a partially completed state