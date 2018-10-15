#### Q: How does the system delete files from S3 endpoint?
A: It doesn't, intentionally, by design.  It doesn't even use credentials _capable_ of deletion.  Test buckets are cleared out automatically by S3 policy.  Production buckets shift objects to Glacier similarly, by policy (the metadata remains available via S3).  

#### Q: Ok then, but how do I delete from S3?
A: You probably don't either, but if you do, you need to get credentials from Ops/Julian.  Alternatively, for a small number of objects, with an appropriate AWS account, you could perform deletions in the dashboard.  The takeaway is that deletion of remote objects is **not** part of the scope of Preservation Catalog.  

#### Q: Updates?
A: Same answer.
