# Fixing an Incomplete Moab Upload

## Symptoms:
A large Moab (>10GB) has only uploaded a portion of its archive files.
The sdr-transfer volume ran out of space during transfers/upload.
The parts_count value of the uploaded segments is incorrect.

## Fix
1. Delete all remaining pieces of the Moab from /sdr-transfers.
2. Delete any pieces of the failing Moab-version that made it to an endpoint.
3. Delete & re-create the ZMV of the failing Moab from PresCat.

`[1] pry(main)> zmv = ZippedMoabVersion.by_druid('dc156hp0190').find_by(version: 1)`

`[2] pry(main)> zmv.destroy`

`[3] pry(main)> CompleteMoab.by_druid('dc156hp0190').first.create_zipped_moab_versions!`

This forces PresCat to re-zip that version and correctly record metadata. 