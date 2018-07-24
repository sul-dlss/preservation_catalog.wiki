Replicating is simpler compared to the older approach documented below. You no longer need to explicitly set up credentials or environment variables, or set up workers. In brief, you will just need to find an object to replicate, and then hand off the druid and version of the object to the `ZipmakerJob`.

Look for an object to replicate. Find a `PreservedCopy` that either has `ZippedMoabVersions` to replicate, or `create_zipped_moab_versions!` for it.

```ruby
[19] pry(main)> pc = PreservedCopy.find(1405061)
=> #<PreservedCopy:0x0000000005c50c60
 id: 1405061,
 version: 1,
 preserved_object_id: 1405053,
 endpoint_id: 14,
 created_at: Tue, 24 Jul 2018 18:28:35 UTC +00:00,
 updated_at: Tue, 24 Jul 2018 18:28:35 UTC +00:00,
 last_moab_validation: Tue, 24 Jul 2018 18:28:35 UTC +00:00,
 last_checksum_validation: Tue, 24 Jul 2018 18:28:35 UTC +00:00,
 size: 20140,
 status: "ok",
 last_version_audit: Tue, 24 Jul 2018 18:28:35 UTC +00:00>
[20] pry(main)> pc.zipped_moab_versions
=> []
[21] pry(main)> pc.create_zipped_moab_versions!(1)
=> [#<ZippedMoabVersion:0x0000000005d4bc00
  id: 15,
  version: 1,
  last_existence_check: nil,
  preserved_copy_id: 1405061,
  zip_endpoint_id: 1,
  created_at: Tue, 24 Jul 2018 20:08:22 UTC +00:00,
  updated_at: Tue, 24 Jul 2018 20:08:22 UTC +00:00,
  status: "unreplicated">,
 #<ZippedMoabVersion:0x0000000005d5b3f8
  id: 16,
  version: 1,
  last_existence_check: nil,
  preserved_copy_id: 1405061,
  zip_endpoint_id: 2,
  created_at: Tue, 24 Jul 2018 20:08:22 UTC +00:00,
  updated_at: Tue, 24 Jul 2018 20:08:22 UTC +00:00,
  status: "unreplicated">]
[22] pry(main)> pc.replicate!
Enqueued ZipmakerJob (Job ID: 53eafb1e-e5fc-43b9-9ec0-feabb5e330a9) to Resque(zipmaker) with arguments: "sv273fn1122", 1
=> #<ZipmakerJob:0x0000000005df7aa0 @arguments=["sv273fn1122", 1], @executions=0, @job_id="53eafb1e-e5fc-43b9-9ec0-feabb5e330a9", @priority=nil, @queue_name="zipmaker">
```

You can then verify whether the object has replicated via the `awscli`:
```bash
$ AWS_PROFILE=us_east_1 aws s3 ls s3://sul-sdr-aws-us-east-1-archive/sv/273/fn/1122/sv273fn1122.v0001.zip
2018-07-24 13:08:36      22792 sv273fn1122.v0001.zip
$ AWS_PROFILE=us_west_2 aws s3 ls s3://sul-sdr-aws-us-west-2-archive/sv/273/fn/1122/sv273fn1122.v0001.zip
2018-07-24 13:08:34      22792 sv273fn1122.v0001.zip
```

----BELOW IS OUTDATED----

Replicating 1 druid, version preserved copy to sul-sdr-aws-us-east-1-test and sul-sdr-aws-us-west-2-test. Note: The preservation_policy must be set to default.

### **First Terminal Window:**
Now that we have set up the AWS Credentials, we can now use the following command to load the environment variables needed.
```sh
export AWS_PROFILE=us_east_1
export AWS_BUCK_NAME=sul-sdr-aws-us-east-1-test
```
---OLD---

Load all environment variables needed for the east endpoint. This includes the AWS_BUCKET_NAME, AWS_SECRET_ACCESS_KEY, AWS_REGION, and AWS_ACCESS_KEY. Once the environment variables are loaded up, start the us east worker. 
```sh
[pres@preservation-catalog-stage-02 current]$ . aws_east_env.sh  
[pres@preservation-catalog-stage-02 current]$ env | grep AWS  
AWS_BUCKET_NAME=sul-sdr-aws-us-east-1-test  
AWS_SECRET_ACCESS_KEY=  
AWS_REGION=us-east-1   
AWS_ACCESS_KEY_ID=  
```
---OLD---
```ruby
[pres@preservation-catalog-stage-02 current]$ RAILS_ENV=production QUEUE=s3_us_east_1_delivery bundle exec rake resque:work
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
[pres@preservation-catalog-stage-02 current]$ RAILS_ENV=production QUEUE=s3_us_west_2_delivery bundle exec rake resque:work
```

The Zipmaker, zips_made, endpoint_events, and results_recorder workers should already be waiting for work, thanks to `resque-pool`. If `resque-pool` is not running then in another terminal window you will want to run the following command:
```ruby
RAILS_ENV=production QUEUES=zipmaker,zips_made,endpoint_events,results_recorder bundle exec rake resque:work
```

### **Third Terminal Window:**
You should be able to run `replicate!` on the `PreservedCopy` you want to replicate, but the below is another way to do that.

Looking for an object to replicate. Find an unreplicated preserved_copy, get its correlated preserved_object and run PO.create_archive_preserved_copies(archive_version).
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
