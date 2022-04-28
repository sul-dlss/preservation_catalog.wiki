# Ceph Errors

## Troubleshooting

### Errno::EACCES: Permission denied @ rb_file_s_size

What to do:

1. Read the information below on Ceph Errors
2. Determine if this is occurring in a context where it will be retried automatically.  Determine this by looking at the Honeybadger breadcrumbs section.

- Audit Checks (m2c (MoabToCatalog), c2m (CatalogToMoab), cv (ChecksumValidation)) - can **ignore**; such validations are rerun ?weekly?.
- Cloud Replication (anything with Replication*, Zip*, in the breadcrumbs) - **you must retry**; PreservationCatalog uses resque which does _NOT_ do automatic retries.  
- PreservationIngestWF failure (ValidateMoab without m2c or c2m, ...) -- **Andrew re-runs** the failed steps every work day - check in with him.

3. If you need to retry:
    1. Visit https://preservation-catalog-web-prod-01.stanford.edu/resque/failed
    2. Click on the appropriate Failed queue
    3. Retry the job via Resque GUI
    4. Remove the failure you just retried from the failure queue in the Resque GUI- it will appear again if it fails again.
    5. Resolve the HoneyBadger error -- it will appear again if it fails again.


## What Do Ceph Errors Look Like?  How Do We Know If It's a Ceph Error?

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
