# Preservation Catalog

## Documentation and Status Resources

### GUIs for status info and application management

#### preservation_catalog dashboard
[PresCat Dashboard](https://preservation-catalog-web-prod-01.stanford.edu/dashboard)

The front page of this dashboard will show summary info about the health of preservation_catalog, with some guidance about how to interpret the numbers.

There is also a search box in the top bar, into which a druid can be entered, to pull up summary info ("show page") about the preservation status of the object (previously this had to be obtained by querying on the Rails console, or using Rake tasks for some of the more common queries -- these options are still available for e.g. bulk investigation, which may be useful when there are many errors after something like a network outage or other inter-service issue).

From the show page for the druid, you can also trigger the two most common/useful audits: checksum validation, and replication audit.  These audits will update the relevant database records (`MoabRecord` or `ZippedMoabVersion`) with the audit results (e.g. current high-level status, summary message from the audit).  They will also send Honeybadger alerts if any consistency issues are detected.  Checksum validation will run a full fixity check to confirm consistency of the object using the Moab's internally stored checksum data.  Replication audit will query cloud endpoints to make sure that they have all of the expected archive zips, and that the sizes of those zips are of the expected minimum.  If any copies are missing entirely from cloud endpoints, replication audit will queue a replication job to backfill the missing archive content.

#### Async jobs dashboard
[Sidekiq Dashboard](https://preservation-catalog-web-prod-01.stanford.edu/queues)

From here:
* worker management processes can be quieted (so that they stop picking up new jobs from queues, while finishing work in progress).  Note, it is not possible to "unquiet" a Sidekiq process: once the process has been quieted, and all its threads have finished their WIP, the process must be stopped from Sidekiq console or killed from the command-line.  At which point systemd should quickly start a replacement process.  _NOTE_: this means that any quieted process will come back immediately upon VM restart.
* queues can be paused (so that new new jobs from the queue are picked up, but WIP will be finished).
* queues can be unpaused (unlike worker process quieting).

If you want to pause running jobs of a certain type for maintenance reasons, e.g. networked storage is going offline for extended maintenance, **pausing** queues and letting WIP finish is the recommended approach, so that work doesn't unexpectedly start back up if a worker VM is restarted.

### Docs

See hand-written table of contents (sidebar) and error message triage guide below for highlighted wiki pages, and also:

* [README](https://github.com/sul-dlss/preservation_catalog/blob/main/README.md)
* [DevOpsDocs](https://github.com/sul-dlss/DevOpsDocs/tree/master/projects/preservation)

## Troubleshooting

### Error messages and symptoms

#### Moab auditing and `preservationIngestWF` symptoms

* [Invalid checksum](Moab-Audit-Failures)
* [Deposit bag was missing HB alert](Deposit-bag-was-missing)

#### Replication symptoms
* [Aws:S3:Errors::BadRequest](Replication-errors)
* [Aws:S3:Errors::Http500Error](Replication-errors)
* [Aws:S3:Errors::InternalError](Replication-errors)
* [Aws:S3:MultipartUploadError](Replication-errors)
* `ReplicationJob` failures, `Audit::ReplicationAuditJob` failures
  * _Jan 2026 document failures and remediation techniques as they are discovered. These jobs are refactorings of the prior replication pipeline and replication audit functionality. We have not yet run into unexpected failures/errors in production._

#### Other error messages and symptoms
* [Errno::EACCES: Permission denied @ rb_file_s_size](Ceph-Errors)
* [[validate‐moab or update‐moab step fails during preservationIngestWF]]
  * "Problem with Moab validation run …" -- failed `validate-moab` workflow step (`preservationIngestWF`)
  * `update-moab : No such file or directory @ rb_sysopen - /pres-04/sdr2objects/bc/123/df/4567/bc123df4567/v0001/manifests/versionInventory.xml`
* [Long job queues](Job-queues)
