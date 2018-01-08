
### Database:  PreservedCopy Status
We have a status field in the PreservedCopy table to indicate "the current status (on 'disk') of the particular copy 

### ReST call results
(ReST calls TBD)
ReST calls will need to return the correct HTTP status code, and should also include detailed information about any successful checks or failures.

### PreservedObjectHandler result codes
These are meant to provide:
1. a way to get to the correct HTTP response code for ReST calls routed via controller
2. a way to keep information that will ultimately be reported.  Reporting methods currently include logs as well as reporting validation errors via dor workflows (so the errors show up in argo for the individual objects and also in the workflow queues).  In the future, this may also include reporting to the provenance database as well.


PreservedCopy Status vs. Pohandler result code vs logging vs errors to honeybadger vs errors to dor workflows