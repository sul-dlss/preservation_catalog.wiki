
### Database:  PreservedCopy 
#### Status
We have a status field in the PreservedCopy table to indicate "the current status (on 'disk') of the particular copy."  

Examples:
1.  If a Moab on disk 12 is version 3, and the catalog thinks it should be version 4 (e.g. for a C2M version check), then the "status" is `PreservedCopy::EXPECTED_VERS_NOT_FOUND_ON_STORAGE_STATUS`.

2.  (NOTE:  question for Lynn/Julian here.  See PR #439) There is a call to pohandler.update_version.  incoming version should be greater than catalog version (incoming > catalog).  If this is NOT true, **_and if we trust the incoming version_,** then we should set the status to "whoa! this catalog version isn't what I expected!" or `PreservedCopy::EXPECTED_VERS_NOT_FOUND_ON_STORAGE_STATUS`

Note:  if the call is coming from ingest robot, then _we can trust the incoming version_.  If
- incoming version = catalog version + 1:  perfect.  update catalog version.  Joy to the world.
- incoming version = catalog version + (more than 1):  report error to dor workflows.  log error.  But go ahead and update the catalog.
- incoming version = catalog version OR incoming version < catalog version:  report error to dor workflows.  log error.  Do not update.  Do not pass go.

3.  We run moab validation against an online Moab, and it fails.  We set status to PreservedCopy::INVALID_MOAB_STATUS. The PreservedCopy entry retains this status until moab validation is run on the actual object again and it passes.

#### Timestamps
Set to last time the check was performed.  (Not last time the check was successful - we use the timestamps to determine which objects haven't been checked since xxx.)

### ReST call results
(ReST calls TBD)
ReST calls will need to return the correct HTTP status code, and should also include detailed information about any successful checks or failures.

For example, if a ReST call is made with invalid arguments (e.g. a druid 'abc'), then the HTTP status code returned should be different than a ReST call made with valid arguments when the object doesn't pass validation.

### PreservedObjectHandler result codes
These are a coding artifact allowing granular information to be reported to callers.  Specifically, these are meant to provide:
1. a way to get to the correct HTTP response code for ReST calls routed via controller
2. a way to keep information that will ultimately be reported.  Reporting methods currently include logs as well as reporting validation errors via dor workflows.  In the future, this may also include reporting to the provenance database as well.

### Logging
This is our current way of outputting information that something happened and what it discovered/did.  Eventually, this information will be recorded in a provenance db, but for now, logging is the provenance db.  We want to log every check that happened and its result, at a minimum.

### Dor workflow reporting
This enables any validation errors to be visible in Argo for the individual objects as well as aggregate errors shown in the in the workflow queue views in Argo.  Our workflows implementation means that we can only report a status of "error" for a given workflow step, though we can include a detailed message about the error.  So we are perhaps most interested in steps such as "moab_validation" "m2c-check-existence" and the like, with details about errors in the workflow step message.

### Honeybadger reporting
Honeybadger is used for "the app isn't working" type errors.  So these should NOT include any error states for particular preservation objects, but instead will have errors like "cannot access the database".