# Preservation Catalog

## Documentation and Status Resources

### GUIs for status info and application management

#### preservation_catalog dashboard
[PresCat Dashboard](https://preservation-catalog-web-prod-01.stanford.edu/dashboard)

The front page of this dashboard will show summary info about the health of preservation_catalog, with some guidance about how to interpret the numbers.  It will also allow launching the two most useful object audits.  For more detail, see [[Application management GUIs]].

#### Async jobs dashboard
[Sidekiq Dashboard](https://preservation-catalog-web-prod-01.stanford.edu/queues)

For more detail, and for usage and planned outage advice, see [[Application management GUIs]].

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
