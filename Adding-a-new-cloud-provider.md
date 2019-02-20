### Overview 

Your mileage may vary, but this document of the steps we took to set up a new archive endpoint in the IBM cloud should get you started adding a new cloud provider to the [preservation_catalog](https://github.com/sul-dlss/preservation_catalog).

That said, you will need to make changes to three repositories for the following reasons:
- [shared_configs](https://github.com/sul-dlss/shared_configs) to set up a pool of workers for the endpoint 
- [puppet](https://github.com/sul-dlss/puppet) to set up credentials and a service for the worker pool
- [preservation_catalog](https://github.com/sul-dlss/preservation_catalog) to set up the application's interface to the cloud, additional tooling for deployment and ci, and tests. 

To dig a little deeper ...

### Shared Configs
Since we use [resque-pool](https://github.com/nevans/resque-pool) to manage workers, and you want a pool of workers to deliver `DruidVersionZips` to your new endpoint, you will need to specify the name of your pool and the number of workers it contains in a configuration file for [resque-pool](https://github.com/nevans/resque-pool) to consume. For a general example, see [the sample config file in the preservation_catalog](https://github.com/suldlss/preservation_catalog/blob/master/config/resque-pool.yml#L8). In the case of adding the IBM endpoint, see [the appropriate branch of shared_configs](https://github.com/sul-dlss/shared_configs/blob/preservation-catalog-prod/config/resque-pool-south.yml). Note for future reference that the name of the pool must correspond to the name you `queue_as` in `ActiveJob`, as [seen here](https://github.com/sul-dlss/preservation_catalog/blob/master/app/jobs/ibm_south_delivery_job.rb#L3) in order for the application to hand off to the right workers.

### Puppet
The workers live on a set of virtual machines that use [puppet](https://github.com/sul-dlss/puppet) to manage credentials for cloud providers and a service for starting and stopping worker pools. [See here](https://github.com/sul-dlss/puppet/pull/3913/files) for an example that sets up the puppet role necessary for doing those things in our infrastructure.

### Preservation Catalog
Finally, [see here](https://github.com/sul-dlss/preservation_catalog/pull/1136) for an example of a pull request that sets up the application code, tests, and configuration for the IBM cloud. 


