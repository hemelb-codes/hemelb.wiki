h2. Fabric 


HemeLB uses "Fabric":http://docs.fabfile.org to facilitate deployment to remote systems.

This can checkout the code from source control, launch the wiki:CMake builds, and run unit-tests or jobs.

h3. Installation 


Fabric is a python tool, and may be installed with:

<pre><code>
sudo easy_install fabric
</code></pre>

Canopy users should instead use the Canopy package manager.

Note from Hywel: I couldn't get anything working with version less than 1.3. So do this instead:
<pre><code>
sudo easy_install fabric==1.3
</code></pre> 

h4. Optional: Installation through setup.py in user space 


Sometimes, it's impossible to easily install a Python distribution, e.g. on major supercomputers such as Titan.

An alternative way to install Fabric is to download the source, and run setup.py as follows:
<pre><code>
python setup.py build
python setup.py install --user --prefix=
</code></pre>

This will setup Fabric in ~/.local/lib/python2.6/site-packages.

h3. Getting started 


You may also need to use the command `fab` rather than `fabric`.

The fabric setup resides in the source:deploy section of the HemeLB mercurial repository.

User-specific information such as remote machine user-ids should be added to a [[source:deploy/machines_user_example.yml | machines_user.yml]] file placed in the deploy/ folder, which you should create by copying machines_user_example.yml and modifying it to specify your own username. In this file, you also specify where, locally, you wish to store HemeLB setuptool profiles, config files, and results.

To get started with a fresh HemeLB deploy on a remote for which you've not used fabric before, type

<pre><code>
fab <machine> cold
</code></pre>

at your command prompt.

To see that this works, submit a unit-testing job to the remote queue via:

<pre><code>
fab <machine> test
</code></pre>

Once the job is finished, run

<pre><code>
fab <machine> fetch_results
</code></pre>

To submit a real HemeLB job, try:

<pre><code>
fab <machine> hemelb:config=cylinder
</code></pre>

h3. Basic usage 


Fabric creates a series of "tasks", which can be invoked by typing
<pre><code>
fab <taskname>
</code></pre>

at any location within the HemeLB repository. (Fabric looks above the current working directory to find a fabric configuration file. The HemeLB file source:fabfile.py resides in the top of the repository.)

Multiple fabric tasks can be specified at the command line, and are executed in turn.

<pre><code>
fab <task1> <task2>
</code></pre>

The HemeLB fabric setup provides a series of tasks to set up the name of the remote machine, which are typically used as the first task of the sequence. Most tasks which expect a remote machine configuration will fail if not preceded by a machine selection task. Thus, typically, one executes fabric via:

<pre><code>
fab <machinename> <tasks>
</code></pre>

for example

<pre><code>
fab hector cold
</code></pre>

Machines defined so far:
* localhost - ssh into this machine, pretending it is a fabric remote
* planck - James H's CCS linux box.
* julian - Rupert's CCS Mac.
* oppenheimer - The UCL chemistry infiniband cluster.
* legion - The UCL legion cluster.
* hector - The UK National supercomputing infrastructure.
* entropy - The CCS fileserver -- (typically only used for result storage tasks, not compute.)

h3. Available tasks 


h4. Managing source code on the remote 


* clone - Delete and checkout the repository afresh from mercurial.
* update - Update the remote from the mercurial repository (actually it seems to update from changes in your local checkout, not the repo)
* patch - Update the remote repository with local changes via a hg diff patch file.
* sync - Update the remote repository with local changes via rsync.
* require_recopy - Notify the CMake "master build" system that the code for hemelb needs to be rebuilt.
  * If you change the code, and then want to build using "configure", "build", "install" tasks, you need to run this or the build will not notice the code has changed.
  * For this reason, if you already have a working set of dependencies built, and change the source code of HemeLB itself, you are better off using the "code_only" tasks, which do not have this requirement.
* revert - Revert local changes in the remote repository.
* send_distributions - Transmit dependency tarballs to remote.
  * Use on systems which don't have access to the web, see below.
* fetch_distributions    Fetch dependency tarballs tfrom remote.

h4. Build HemeLB executables 


Master tasks:

* deploy_cold - Checkout, build, and install hemelb, from new. (Alias 'cold')
* code_only - Configure, build, and install for the /Code C++ c...
* update_build - Update and do incremental build.

Configure:

* configure - CMake configure step for HemeLB and dependencies.
* configure_code_only - CMake configure step for HemeLB code only.

Build:

* build - CMake build step for HemeLB and dependencies, via "master build".
* build_code_only - CMake build step for HemeLB code only, via Code/C[[MakeLists]].txt
* build_python_tools - Build and install python scripts. (Alias: tools)

Install:

* install - CMake install step for HemeLB and dependencies - places binaries and libraries in configured locations.
* install_code_only - CMake install step for HemeLB code only - places binaries and libraries in configured locations.

Clean:

* clean - Clean remote build area. (Via make-clean)
* clear_build - Wipe out existing built and installed HemeLB.

h4. Select remote machine 


* hector - Select parallel nodes of UK national supercomputing service as remote.
* hector_login  - Select serial nodes of UK national supercomputing service as remote
* julian  - Select Rupert's CCS Mac as the remote.
* legion - Select the UCL Legion service as the remote.
* localhost - ssh into the local machine, pretending it is a fabric remote.
* entropy - Select UCL fileserver as current remote
* oppenheimer - Select the UCL Chemistry infiniband cluster as the remote.
* planck - Select James H's CCS linux box as the remote.

==== Manage result and configuration files

Configuration files, setuptool profile files, and job results, are all managed as directories, which bundle together the various files collected for a configuration or result.
The following tasks are used to transfer these to and from remotes. 

* fetch_configs - Fetch config files from the remote.
* fetch_profiles - Fetch results of remote jobs to local result storage.
* fetch_results - Fetch results of remote jobs to local result storage.
* put_profiles - Transfer setuptool profile files to a remote.
* put_results - Transfer result files to a remote.
* put_configs - Transfer config files to the remote.

These tasks use rsync so that if files have not changed, they are not transferred.

Invoked with no arguments, they act on all directories, but a named argument can be supplied thus:
<pre><code>
fab <machine> fetch_results:<job_name>
</code></pre>

where <job_name> is the name defined during job submission, see below.

There are tasks which assist with using setuptool to create configs.

* create_config - Create a config file

Usage:
<pre><code>
fab create_config:<profile_name>[,[[VoxelSize]]=<[[VoxelSize]]>][,Cycles=<Cycles>][,Steps=<Steps>]
</code></pre>

* create_configs - Create many config files, by looping over multiple values of VoxelSize, Cycles, or Steps

Used as create_config, except VoxelSize, Cycles and Steps may be [start:limit:step] tuples, e.g.

<pre><code>
fab create_config:cylinder,[[VoxelSize]]=[0.001:0.011:0.001]
</code></pre>

The end of the range is not included.

The configs so generated, are given names based on a default template:

<pre><code>
${profile}_${[[VoxelSize]]}_${Steps}_${Cycles}
</code></pre>

But this can be modified by giving an optional argument:
<pre><code>
fab create_config:cylinder,config_template="I_like_to_ride_my_bi_${Cycles}"
</code></pre>

h4. Job submission 


* regression_test - Submit a regression-testing job to the remote queue (Alias: regress)
* unit_test - Submit a unit-testing job to the remote queue (Alias: test)
* hemelb - Submit a HemeLB job to the remote queue.

The last of these takes the configuration to use as a compulsory keyword argument, naming the configuration *directory* in the config storage defined in machines_user.yml.

<pre><code>
fab <machine> hemelb:config=<configuration_name>[,<additional_arguments>]
</code></pre>

All these tasks take a number of additional keyword arguments, invoked as
<pre><code>
fab <machine> <task>[:<argname>=<argval>,...]
</code></pre>

These arguments and defaults for the hemelb task are:

* name - A template for the name to use for the job.
  * default for hemelb: '${config}_${build_number}_${machine_name}_$cores'
* cores=4
* images=10
* snapshots=10
* steering=1111 (ID for HemeLB steering session)
* wall_time='0:15:0'
* memory='2G'

An additional task, capable of submitting lots of jobs, is:

* hemelb_profile - Submit HemeLB job(s) to the remote queue based on a setuptools profile

This is risky, as it can overload the remote queue. Typical usage:

<pre><code>
fab oppenheimer hemelb_profile:cylinder,[[VoxelSize]]=[0.0001:0.0011:0.0001],cores=[1:13:1]
</code></pre>

h4. Queue monitoring 


* stat - Check the remote job queue status
* monitor - Report on the remote status every 30 seconds. ctrl-C to interrupt

h3. Creating new machine configurations 


A [source:deploy/machines.yml] machine configuration file specifies machine-specific configurations. This is checked into source control.
The [[source:deploy/machines_user_example.yml | user-specific configuration]] overrides this if present.

The configuration files are "YAML":http://yaml.org/start.html files.

Jobs are submitted via templates, which reside at source:deploy/templates. There's usually one for each batch-system header and one for each job-type.
