_NOTE: These instructions only apply to the `preservationIngestWF` `complete-ingest` step.  A missing deposit bag (or missing files) at an earlier step, e.g. `transfer-object` or `validate-bag`, is a more serious error, and will likely require more intervention or manual remediation (that is also rarer, and the cause tends to be some sort of blip in networked file system consistency across the VMs that access the storage)._

This will show up in Honeybadger, and in the Workflow info (the latter is visible from Argo's object show page). For example:


> `Deposit bag was missing. This is unusual; it's likely that the workflow step ran once before, and failed on the network call to preservation_catalog. Please confirm that druid:yy759hp4897 passes checksum validation in preservation_catalog, and that its preserved version matches the Cocina in dor-services-app.`


If you want to confirm that things are, indeed, fine:

1. Verify that the Cocina stored in dor-services-app agrees with the preservation_catalog entry for the same druid. The former can be viewed via the Argo show page for the item (in either the overview at the top of the show page, or by expanding the actual Cocina JSON).  The latter can be viewed in the preservation_catalog dashboard's show page for the druid (search from the dashboard landing page).
2. Run checksum validation.  The easiest way to do this is now from the preservation_catalog show page for the druid, which provides a button to queue the job.  If errors are detected, a Honeybadger alert will be sent. If the checksum validation passes, the catalog status for the druid will be updated to "ok".


### Other ways to get troubleshooting info:

These might be more convenient if you are troubleshooting many errors, as can happen after e.g. a prolonged network or other inter-service blip.  These can also be more convenient approaches if you're already looking at an object in depth as part of a larger investigation.

1. For verifying that the version matches in preservation and in DSA/cocina: if you'd like to do more detailed examination in pres cat from its rails console, you can also pull up object info via ActiveRecord query (`MoabRecord.by_druid('yy759hp4897')`, `PreservedObject.find_by(druid:'yy759hp4897')`).
2. For triggering checksum validation: if desired, this audit can also be triggered from Rails console (e.g. `MoabRecord.by_druid('yy759hp4897').first.validate_checksums!`); or, by using the Rake task:
```
$ RAILS_ENV=production bin/rake prescat:audit:cv_single['yy759hp4897']
Starting checksum validation for yy759hp4897
This may take some time. Any issues will be reported to Honeybadger.
```