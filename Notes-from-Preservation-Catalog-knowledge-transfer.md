# Preservation Catalog Introduction

These are just the notes I used for the meeting in which we gave the infrastructure team at large an intro to Preservation Catalog.  Saving here just in case they provide a useful overview for future developers.


### What does Preservation Catalog do?
* Maintains a catalog of all objects on all known storage roots
  * A storage root contains a druid tree.  Each full druid path contains a Moab.  Example storage roots are available in `spec/fixtures/`.
    * Moab is our preservation format.  It uses forward-delta versioning to minimize archive size.  Each version directory has metadata about its
    contents, including checksums that can be used for fixity checking.  More information on the Moab perservation format is available here:  http://journal.code4lib.org/articles/8482
* Regularly and continuously checks the integrity of the Moabs it manages, including validation of Moab directory structure and fixity checking of content.
* Replicates Moabs to S3 compatible cloud buckets.
  * our robot infrastructure messages Preservation Catalog when an object has landed on a storage root after ingest or versioning.  Pres Cat replicates the object.
    * If needed, prior versions of an object will be backfilled when the current version is replicated.
    * It is possible for audit to backfill objects that should have been replicated, but which haven't yet.  At the time of this writing (2019-04-24), this functionality
    is not currently enabled, and backfilling must be triggered manually.  Julian manually managed backfilling when the AWS and IBM endpoints were added, after our existing 1.5
    million records were added to PresCat, but as-yet unreplicated.
  * Much of the replication happens automatically via ActiveRecord hooks -- e.g. when a CompleteMoab is created, the associated records for the ZippedMoabVersions are automatically
  created.  Upon creation of those records, a job is queued for each so that the zip file for each version eventually gets created.  After that, each worker calls the next worker in
  the chain upon success (ZipmakerJob -> PlexerJob -> [S3WestDeliveryJob, IbmSouthDeliveryJob] -> ResultsRecorderJob).
    * The worker that makes zips and the worker that does delivery are intentionally designed to not need the DB.  Though they are rails workers in the pres cat app at the moment, we
    could rewrite them in something else in another codebase later, if we felt that would be more performant.  Plexer and ResultsRecorder must query and update the DB, and so have to
    know about it.
* Regularly and continuously audits whether each Moab it knows about is also replicated to the endpoints specified by the applicable preservation policy.


### What's the stack?
* Postgres:  The database of record.  Has metadata about storage locations (Moab Storage Roots) and replication endpoints (Zip Endpoints), as well as the policy info for which Moabs should get replicated
to which archive endpoints.  Also tracks the state of all the Moabs on all the known Moab Storage Roots, as well as their replicated copies on Zip Endpoints.
  * If you're not already pretty comfortable with relational databases, transactions, and ActiveRecord, please read db/README.md.
  * If you're comfortable with those things, feel free to just refer to the schema diagram and the table/terminology explanation sections
    * https://github.com/sul-dlss/preservation_catalog/tree/master/db#what-do-these-table-rows-activerecord-objects-represent-in-the-real-world--a-list-of-the-activerecord-subclasses-and-a-non-exhaustive-list-of-their-fields
* Rails:  We use ActiveRecord heavily for interacting with PG, ActiveJob heavily for implementing workers, and a bit of the web stuff for receiving info from workers.
* Redis, Resque, resque-pool:  For managing workers.




### What sends info to pres cat?
The robots notify pres cat when an object is ingested or versioned, so that it can be added to the catalog, and eventually replicated to the appropriate cloud providers.


### What does pres cat send info to?
* The replication results queue.
* Workflows
  * Solely for the purpose of exposing audit results.  Pres Cat does not act directly on workflow states (though it may act on input from robots that do).


### What can a user do manually with pres cat?
* Query the catalog to see what state a particular object or set of objects is in, how many objects are in a given state for a given storage root, how many objects are in a given state
for a given replication endpoint, etc.
* Integrity check individual objects, lists of objects, objects on a given storage root, etc.
* Replicate objects.  This should only be a manual process when backfilling versions for objects that were added to the catalog before an applicable Zip Endpoint was added.


### What do we know we want to do?
* Spot checking fixity for replicated objects -- e.g. every few days, pull down an object of X size from cloud endpoint, reconstitute the Moab, run checksum validation.
  * https://github.com/sul-dlss/preservation_catalog/issues/1103
* Better surfacing of errors, better visibility into Moabs which aren't in a good state (e.g. checksum validation failures, replication audit failures).  Maybe a simple
dashboard with some useful query results, served from Pres Cat?
* Turn the flat status that objects currently have into a list of error codes.  A single status seemed like a good idea at the start, but as we got into tricky precedence issues
when multiple statuses might apply, we realized that an error code list would have likely been the better choice.  However, we didn't feel we had the time to rework this, and the
impact on existing tests would be significant.
  * https://github.com/sul-dlss/preservation_catalog/issues/1155
* Implement a Trusted Checksum Repository.  See
  * https://github.com/sul-dlss/preservation2017/issues/3
  * https://github.com/sul-dlss/preservation_catalog/issues/60
  * https://github.com/sul-dlss-deprecated/trusted_checksum_repository
