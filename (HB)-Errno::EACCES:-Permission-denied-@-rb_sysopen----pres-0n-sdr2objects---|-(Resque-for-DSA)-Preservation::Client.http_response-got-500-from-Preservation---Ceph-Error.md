# Ceph Errors 

_alias page with more linkable title:_ [[Error reading file content or metadata from Ceph backed storage roots]]

## What Do They Look Like?  How Do We Know If It's a Ceph Error?

Ceph Errors can show up as:
- HoneyBadger "Errno::EACCES: Permission denied @ rb_sysopen - /pres-0n/sdr2objects/ ..."

(which could happen in DorServicesApp as part of "ShelveJob" step for accessioning, or in PreservationCatalog as part of update-moab step.)

This may also appear as a background job error, such as 
- Preservation::Client.http_response got 500 from 

And it can be seen from preservation_catalog VM:
```
./bq499mh5981/v0010/data/metadata:
ls: cannot access ./bq499mh5981/v0010/data/metadata/workflows.xml: Permission denied
ls: cannot access ./bq499mh5981/v0010/data/metadata/events.xml: Permission denied
ls: cannot access ./bq499mh5981/v0010/data/metadata/versionMetadata.xml: Permission denied
total 3
-rw-r--r-- 1 pres pres 2138 May 28 09:37 descMetadata.xml
-????????? ? ?    ?       ?            ? events.xml
-rw-r--r-- 1 pres pres  263 May 28 09:37 provenanceMetadata.xml
-????????? ? ?    ?       ?            ? versionMetadata.xml
-????????? ? ?    ?       ?            ? workflows.xml
```

Errors like this will often cause downstream failures in accessioning or preservation, which may manifest themselves as Zipmaker failures in preservation (see https://preservation-catalog-prod-01.stanford.edu/resque/failed and https://github.com/sul-dlss/preservation_catalog/wiki/Investigating-failed-Resque-Jobs)

## What To Do
Julian likes to see if Ceph can recover by itself but we’re not sure how long he waits.  Andrew says "the longest I’ve waited out ceph is over a week."  (Ew)

Ops has a way to see if the cluster looks healthy overall.

Note that currently:
- a dor-services-app background job gets restarted automatically by sidekiq
- preservation_catalog jobs do NOT restart automatically, but for the preservationIngestWF, Andrew's process to re-run the step every work day and see if it actually works. For a zip replication step ... we can retry a job in the resque failed queues from https://preservation-catalog-prod-01.stanford.edu/resque/overview.

### For High Volume of Objects

The above approach is okay for a small number of objects.  If a high volume of objects is failing, we may want to ask Ops for a metadata service restart.  Consult Julian if at all possible, though there is documentation for ops to do an mds failover.

## When Does This Happen?

The pattern that’s most often associated with ceph errors that show up in accessioning:
1. make a version
2. make a new version shortly thereafter
3. permission denied when some accessioning check has to run (usually a content diff)