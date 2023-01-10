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

