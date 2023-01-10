Replication Flow Diagram:

```mermaid
graph TD;
    PreservedObject.update --> PreservedObject.create_zipped_moab_versions!;
    CreateMoab.create --> PreservedObject.create_zipped_moab_versions!;
    CreateMoab.update --> PreservedObject.create_zipped_moab_versions!;
    PreservedObject.create_zipped_moab_versions! --> ZipmakerJob;
    ZipmakerJob --> DruidVersionZip.find_or_create_zip!;
    DruidVersionZip.find_or_create_zip! --> DruidVersionZipParts.new;
    DruidVersionZipParts.new --> DeliveryDispatcherJob;
    DeliveryDispatcherJob --> S3EastDeliveryJob;
    DeliveryDispatcherJob --> S3WestDeliveryJob;
    DeliveryDispatcherJob --> IbmSouthDeliveryJob;
    S3EastDeliveryJob --> ResultsReporterJob;
    S3WestDeliveryJob --> ResultsReporterJob;
    IbmSouthDeliveryJob --> ResultsReporterJob;
```

## Overview

We preserve Moab objects by zipping up each version and replicating the zipped file to geographically and company diverse endpoints.  Because the Moab format stores each object update as a new version, we are able to preserve new objects as version 1, and subsequent updates according to the Moab version created.   

## What Starts Replication

- **description**
    - after_xxx hooks are used to ensure objects new to PreservationCatalog and new versions of objects already in PreservationCatalog are replicated. 
- **job name | class.method**
    - PreservedObject.update
    - CreateMoab.create
    - CreateMoab.update
- **next job(s) called**
    - PreservedObject.create_zipped_moab_versions!
- **where to find job failures**
    - Honeybadger

