You can determine the number of running workers running by:
- looking at the resque dashboard, e.g.
  - https://preservation-catalog-web-prod-01.stanford.edu/resque/workers # shows worker counts
  - https://preservation-catalog-web-prod-01.stanford.edu/resque

- looking at okcomputer checks, e.g.
  - https://preservation-catalog-web-prod-01.stanford.edu/status/feature-worker-count # shows worker count
  - https://preservation-catalog-web-prod-01.stanford.edu/status/feature-resque-down  (is resque up?)
  - https://preservation-catalog-web-prod-01.stanford.edu/status/all

- looking for running processes on worker VMs with `ps -ef | grep resque`


## Option 1 (Preferred) Via Capistrano
Allows running jobs to finish. For SDR objects with very large files or with tons of small files, some of the preservation jobs can take multiple hours.  

We prefer to let these long jobs finish, and the [resque-pool](https://github.com/nevans/resque-pool) Ruby gem takes care of this for us. Capistrano also lets us restart the workers on _all_ worker VMs with one command:

```
bundle exec cap [prod|stage|qa] resque:pool:hot_swap
```

If there are existing jobs still running when all the new workers come up,the worker count will be higher than expected until the previously running jobs finish.

If you want to gracefully stop the current pool without starting a new set of workers, you can do:

```shell
bundle exec cap [prod|stage|qa] resque:pool:stop  # performs a somewhat graceful shutting down of current worker pool
```

For a list of which signals have what effect on individual resque-pool worker processes, see:  https://github.com/resque/resque#signals

### Configuration for Ubuntu

Note that for the `hot_swap` command to work, the capistrano configs in the app need:

```
# for ubuntu to perform resque:pool:hot_swap
set :pty, true
```

## On Worker VMs (When Capistrano Doesn't Work)

1. You will need to ssh to each VM (preferably using `cap xxx ssh` to be the correct user for the app)
2. You will need to run the commands below as the `pres` user (verify in capistrano configuration and/or puppet)

Worker VMs (as of 2022-05)
- preservation-catalog-prod-02.stanford.edu
- preservation-catalog-prod-03.stanford.edu
- preservation-catalog-prod-04.stanford.edu
- preservation-catalog-stage-02.stanford.edu
- preservation-catalog-qa-02.stanford.edu

### Option 2A. Run the resque-pool command manually

This command will still allow the existing preservation jobs to finish gracefully, as it is what capistrano sends to the VM.

As the `pres` user:

```
cd ~/preservation_catalog/current
RAILS_ENV=production bundle exec resque-pool --daemon --hot-swap
```

### Option 2B. Using systemctl (when you can't run the resque-pool command directly)

_NOTE: as of Aug 2022, this is not working reliably, and in particular isn't playing well with Capistrano's management of resque-pool.  Please run the command given above instead of using systemctl.  see also [this pres issue](https://github.com/sul-dlss/preservation_catalog/issues/1869) about getting systemd to work for managing resque-pool._


### Using kill (when all else fails)

#### Option 2C. Without Capistrano

from the VM, as `pres` user:

1. Find the pid of resque-pool-master `ps -ef | grep resque-pool-master`
2. ```kill -s QUIT <resque-pool-master-pid>``` -- this will immediately stop worker processes without work in progress, and will allow worker processes that have WIP to finish that work, at which point they'll exit.  See https://github.com/resque/resque#signals
3. Use `ps -ef | grep resque` to determine if the old workers have stopped.
4. If the workers didn't stop, you may need to use more aggressive options with the kill command.  If you believe (from e.g. watching IO using `htop` or other tools) that the worker is stuck, or you need to stop it before it completes its work in progress, first try a plain `kill` on the worker process ID in question.  If that doesn't stop the worker, you may have to `kill -9 <PID>` on the worker process ID in question.
5. Start resque-pool, as the `pres` user:

    ```
    cd ~/preservation_catalog/current
    bundle exec resque-pool --daemon --hot-swap --environment production
    ```
