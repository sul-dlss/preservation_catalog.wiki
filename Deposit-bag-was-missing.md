This will be raised in Honeybadger. For example:
```
Deposit bag was missing. This is unusual; it's likely that the workflow step ran once before, and failed on the network call to preservation_catalog. Please confirm that druid:yy759hp4897 passes checksum validation in preservation_catalog, and that its preserved version matches the Cocina in dor-services-app.
```

If you want to confirm that things are, indeed, fine:

1. Verify that the version in Argo for the item, matches the preserved version (`MoabRecord.by_druid('yy759hp4897')`, `PreservedObject.find_by(druid:'yy759hp4897')`).
2. Run checksum validation:
```
$ RAILS_ENV=production bin/rake prescat:audit:cv_single['yy759hp4897']
Starting checksum validation for yy759hp4897
This may take some time. Any issues will be reported to Honeybadger.
```