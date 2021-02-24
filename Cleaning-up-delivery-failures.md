If you discover failures in the delivery queues, you may need to delete and zip parts and re-kick off the jobs.

```
druid='vv097kh3938'

p = PreservedObject.find_by(druid:druid)
File.exists?(dvz.file_path)
dvz = DruidVersionZip.new(druid, p.current_version, p.send(:moab_replication_storage_location))
#dvz.find_or_create_zip!

# note: may need to delete the zip and md5 file in the /sdr-transfers if it exists using the dvz object
# note: get the appropriate endpoint for the queue showing the delivery failure and use it below
# note: specify the specific version you want to operate on

zip_endpoint_id = ZipEndpoint.find_by(endpoint_name:'ibm_us_south')
p.zipped_moab_versions.joins(:zip_parts).where(version: 1, zip_endpoint_id: zip_endpoint_id, zip_parts: {status:'unreplicated'})

p.zipped_moab_versions.joins(:zip_parts).where(version: 1, zip_endpoint_id: zip_endpoint_id, zip_parts: {status:'unreplicated'}).first.zip_parts.first.destroy
p.zipped_moab_versions.where(version: 1, zip_endpoint_id: zip_endpoint_id).first.destroy
p.create_zipped_moab_versions!
```

Todo:
- vv097kh3938 may be in a partially completed state