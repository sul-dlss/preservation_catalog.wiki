#### Q: How does the system delete files from S3 endpoint?
A: It doesn't, intentionally, by design.  It doesn't even use credentials _capable_ of deletion.  Test buckets are cleared out automatically by S3 policy.  Production buckets shift objects to Glacier similarly, by policy (the metadata remains available via S3).  

#### Q: Ok then, but how do I delete from S3?
A: You probably don't either, but if you do, you need to get credentials from Ops/Julian.  Alternatively, for a small number of objects, with an appropriate AWS user account, you could perform deletions in the dashboard.  The takeaway is that deletion of remote objects is **not** part of the scope of Preservation Catalog.  

#### Q: Updates?
A: Same answers.

#### Q: No, really, I gotta delete/update.
A: OK, but here's a warning.

`WARNING`: if you are going to delete/update any one Zip part (w/ special creds), you **must** delete ALL the Moab's associated zip parts on that endpoint, then upload them all.  You should also delete the corresponding rows in `zip_parts` for that endpoint *before* replication. See: https://github.com/sul-dlss/preservation_catalog/wiki/Fixing-an-Incomplete-Moab-Upload and do the thing to to delete a specific ZMV (deleting a ZMV deletes all associated zipparts from PresCatDB). 

Regenerating all parts is required to get one "replacement" part anyway, so the only additional cost redelivering the rest. 

**TL;DR**: a zip_part is useless without all the other parts in its cohort.  An new `.z03` part is not necessarily a swap-in replacement for an old `.z03` for the same input unless it is the same binary content (in which case you wouldn't need to update it).  See [Threat: Implementation Drift](https://github.com/sul-dlss/preservation_catalog/wiki/Zip-Creation#threat-implementation-drift) for more details.