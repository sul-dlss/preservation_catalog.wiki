# Fixing an Incomplete Moab Upload

## Symptoms:
A large Moab (>10GB) has only uploaded a portion of its archive files.
The sdr-transfer volume ran out of space during transfers/upload.
The parts_count value of the uploaded segments is incorrect.

## Fix
1. Delete all remaining pieces of the Moab from /sdr-transfers. _(can be done by dev or ops from any of pres cat prod worker boxes, i.e. any other than -01)_
2. Delete any pieces of the failed Moab-version upload that made it to an endpoint from that one endpoint. _(ops task)_
3. Delete & re-create the ZMV of the failing Moab from PresCat. _(dev task, see below)_

```ruby
[1] pry(main)> zmv = ZippedMoabVersion.by_druid(druid).where(zip_endpoint: ZipEndpoint.where(endpoint_name: endpoint_name)).find_by!(version: version)

[2] pry(main)> zmv.destroy

[3] pry(main)> CompleteMoab.by_druid('dc156hp0190').find_each(&:create_zipped_moab_versions!)
```

This forces PresCat to re-zip that version and correctly record metadata. 