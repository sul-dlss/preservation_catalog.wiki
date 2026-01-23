# Preservation Catalog Overview

## What does Preservation Catalog do?
* Maintains a catalog of all objects on all known storage roots
  * A storage root contains a druid tree.  Each full druid path contains a Moab.  Example storage roots are available in `spec/fixtures/`.
    * Moab is our preservation format.  It uses forward-delta versioning to minimize archive size.  Each version directory has metadata about its
    contents, including checksums that can be used for fixity checking.  More information on the Moab perservation format is available here:  http://journal.code4lib.org/articles/8482
* Regularly and continuously checks the integrity of the Moabs it manages, including validation of Moab directory structure and fixity checking of content.
* Replicates Moabs to S3 compatible cloud buckets.
  * our robot infrastructure messages Preservation Catalog when an object has landed on a storage root after ingest or versioning.  Pres Cat replicates the object.
    * If needed, prior versions of an object will be backfilled when the current version is replicated.
    * If needed, missing parts will be backfilled by a replication audit.
* Regularly and continuously audits whether each Moab it knows about is also replicated to the endpoints.

## What sends info to pres cat?
The robots notify pres cat when an object is ingested or versioned, so that it can be added to the catalog, and eventually replicated to the appropriate cloud providers.

## What does pres cat send info to?
Pres Cat reports events to the DSA event service.

Various DSA services (e.g., Argo) interact with Pres Cat via Pres Cat's API (e.g., to retrieve files or check the preservation status).
