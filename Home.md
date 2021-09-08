# Preservation Catalog

Welcome to the Preservation Catalog wiki! Preservation Catalog, or "PresCat," is a Rails application that tracks, audits, and replicates archival artifacts associated with objects deposited into the Stanford Digital Repository.

See the sidebar to drill down and find the documentation you seek.

**Note to wiki editors**: if you add a page, please remember to add a link into the sidebar for easier discovery and navigation!  Please also consider updating the troubleshooting guide below.

**Note to readers**:  if you don't see what you're looking for in the sidebar's Table of Contents, browse/search Github's autogen ToC in the "Pages" section above the handmade ToC (this links to all pages in the wiki).

## Help! I don't know what I'm looking for, but I have to troubleshoot something.

### Asynchronous Job Failures

#### How you might notice this problem

* Honeybadger alerts on code in `app/jobs/`
* entries in a Resque web console failure queue -- e.g. `zipmaker_failed`, `*_delivery_failed` (e.g. `s3_us_west_2_delivery_failed`), `zip_endpoint_events_failed`, etc.

#### Useful troubleshooting links

* [[Investigating failed Resque Jobs]] -- programmatically examining failures in general, cleaning up `zipmaker_failed` queue in particular
* [[Error reading file content or metadata from Ceph backed storage roots]] -- the cause of many a `zipmaker_failed` entry
* [[Cleaning up delivery failures]]
* [[Fixing an Incomplete Moab Upload]] -- for large (>10 GB) Moab versions split into multiple `ZipPart`s

### Audit Failures

An audit job (scheduled or manually triggered) examines an on prem or cloud copy, and detects possibly missing or corrupt data.

#### How you might notice this problem

* Honeybadger sends and alert stating an audit of a particular druid (e.g. checksum validation, part replication audit) determined that there is a problem with the Moab and/or its expected cloud copies.
* An audit is run manually, and the status of the relevant `CompleteMoab`s or `ZipPart`s is queried when the job completes, and is found not to be `ok`.

#### Useful troubleshooting links

* [[Validations for Moabs]]
* [[Audit Failures (Checksum Validation, etc)]]
* [[Investigating a druid with replication errors]]
* [[Fixing an Incomplete Moab Upload]] -- for large (>10 GB) Moab versions split into multiple `ZipPart`s
* [[Cleaning up delivery failures]]
* [[Fixing a stuck Moab]] _a bit old/specific, but useful example_
* [[A Moab Has Moved]]

### Something is wrong with the job system (too many workers, too few workers, resque-pool start/re-start/stability problems, etc)

#### Too many workers

##### How you might notice this problem

* nagios alert that worker count is too high
* notice that worker count is too high when manually visiting the Resque web console or the okcomputer status page (`/status/all`)

##### Troubleshooting

* when re-starting (as happens when deploying), resque-pool hotswap attempts to wind down all work in progress gracefully, by first shutting down all idle workers in the current pool, then starting a new pool, then allowing the old pool to shut down once all of its busy workers have finished and terminated upon completing their WIP.
  * you can detect this by running `ps -ef | grep resque` on each of the worker VMs.

#### Too few workers

* is resque-pool currently running on all of the worker boxes?

#### resque-pool seems to be crashing periodically, not restarting correctly, etc