Replicating 1 druid, version preserved copy to sul-sdr-aws-us-east-1-test and sul-sdr-aws-us-west-2-test. Note: The preservation_policy must be set to default.

### **First Terminal Window:**
Load all environment variables needed for the east endpoint. This includes the AWS_BUCKET_NAME, AWS_SECRET_ACCESS_KEY, AWS_REGION, and AWS_ACCESS_KEY. Once the environment variables are loaded up, start the us east worker. 
```sh
[pres@preservation-catalog-stage-02 current]$ . aws_east_env.sh  
[pres@preservation-catalog-stage-02 current]$ env | grep AWS  
AWS_BUCKET_NAME=sul-sdr-aws-us-east-1-test  
AWS_SECRET_ACCESS_KEY=  
AWS_REGION=us-east-1   
AWS_ACCESS_KEY_ID=  
```
```ruby
[pres@preservation-catalog-stage-02 current]$ RAILS_ENV=production QUEUE=preservation_catalog_production_s3_us_east_1_delivery bundle exec rake resque:work
```
Do the same steps for the west endpoint in a second terminal window.

### **Second Terminal Window:**
```sh
[pres@preservation-catalog-stage-02 current]$ . aws_west_env.sh  
[pres@preservation-catalog-stage-02 current]$ env | grep AWS  
AWS_BUCKET_NAME=sul-sdr-aws-us-west-2-test  
AWS_SECRET_ACCESS_KEY=  
AWS_REGION=us-west-2  
AWS_ACCESS_KEY_ID=  
```
```ruby
[pres@preservation-catalog-stage-02 current]$ RAILS_ENV=production QUEUE=preservation_catalog_production_s3_us_west_2_delivery bundle exec rake resque:work**
```

For the third terminal window we are going to start the Zipmaker, zips_made, endpoint_events, and results_recorder workers.
 
### **Third Terminal Window:**
```ruby
[pres@preservation-catalog-stage-02 current]$ RAILS_ENV=production QUEUES=preservation_catalog_production_zipmaker,preservation_catalog_production_zips_made,preservation_catalog_production_endpoint_events,preservation_catalog_production_results_recorder bundle exec rake resque:work
```

### **Fourth Terminal Window:**
Looking for an object to replicate. Find an unreplicated preserved_copy, get its correlated preserved_object and run PO.create_archive_preserved_copies(archive_version)
``` ruby
[pres@preservation-catalog-stage-02 current]$ bundle exec rails console production
Loading production environment (Rails 5.1.5)   
pry(main)> PreservedCopy.third.preserved_object.create_archive_preserved_copies(3) Note: This Method name will change.  
pry(main)>pc_east = PreservedCopy.find(9125)  
=> #<PreservedCopy:0x000000000523e8f8  
 id: 9125,  
 version: 3,  
 preserved_object_id: 2,
 endpoint_id: 12,
 created_at: Fri, 15 Jun 2018 21:09:22 UTC +00:00,
 updated_at: Fri, 15 Jun 2018 21:09:22 UTC +00:00,
 last_moab_validation: nil,
 last_checksum_validation: nil,
 size: 39384,
 status: "unreplicated",
 last_version_audit: nil>
pry(main)> pc_east.endpoint  
=> #<Endpoint:0x0000000003c62ca0  
 id: 12,  
 endpoint_name: "aws_s3_east_1",  
 created_at: Thu, 14 Jun 2018 22:35:42 UTC +00:00,  
 updated_at: Thu, 14 Jun 2018 22:35:42 UTC +00:00,  
 endpoint_node: "us-east-1",  
 storage_location: "sul-sdr-aws-us-east-1-test",  
 endpoint_type_id: 3,  
 delivery_class: S3EastDeliveryJob>   
```
_Can similarly set the **pc_west** variable like above._  

```ruby
pry(main)> ZipmakerJob.perform_later('bb214wm4472', 3)  
Enqueued ZipmakerJob (Job ID: 9f381ec3-6f5e-4dea-abf2-0f147743b54b) to Resque(preservation_catalog_production_zipmaker)   with arguments: "bb214wm4472", 3  
=> #<ZipmakerJob:0x0000000003aabdf8  
 @arguments=["bb214wm4472", 3],  
 @executions=0,  
 @job_id="9f381ec3-6f5e-4dea-abf2-0f147743b54b",  
 @priority=nil,  
 @queue_name="preservation_catalog_production_zipmaker">  
[4] pry(main)> exit
```

Now check your logs to make sure the Queues were enqueued and the jobs were performed. From your desktop, you can double check to see if your object was replicated to the cloud by doing the following:
```sh
brew install awscli
```
When checking US EAST or US WEST make sure the credentials are loaded up in your environment, by following the same steps as above.  
Example command to check a bucket, swap the druid, version and east-1/west-2
```sh
aws s3 ls s3://sul-sdr-aws-us-west-2-test/bb/107/kv/3508/bb107kv3508.v0001.zip
Output> 2018-06-13 17:05:27 695705169 bb102kv3508.v0001.zip
```
Your object has been successfully replicated!
