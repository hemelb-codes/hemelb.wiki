h2. The HemeLB analysis tool 


This is located at source:Tools/analysis

To set this up:, 
* copy source:Tools/analysis/config_example.yml as source:Tools/analysis/config.yml
* fill in your details: the results node should point to the same place as your deploy/machines_user.yml does
* The reports folder will need to be created by you with mkdir

Now, you can examine your HemeLB results with this tool, for example:

<pre><code>
cd Tools/analysis
python curate.py display name cores velocity
</code></pre>

NOTE: you should use (at least) python 2.7 to run this, and have no python2.6 packages in your PYTHONPATH.

h3. curate.py 


Syntax:

python curate.py [[--<prop> | <value>]]... <command> <args>

Where <prop> is any result property, this filters the displayed/acted on results using the property
e.g.
python curate.py --machine hector display name

Special filters:
--latest <n> : display the latest n results
--prop "<value" : display results with prop less than value (or > greater or ! not equal)

h3. Available commands 


* display <prop>...
Display the given properties for the selected results
<pre><code>
python curate.py --machine hector --latest 5 display cores velocity
</code></pre>
* inspect
Display all properties for the given results
* delete
Delete the results
* accept/reject
Set/unset an "acceptance" property on results to true
e.g.:
<pre><code>
python curate.py --machine hector --velocity None reject
python curate.py --acceptance False delete
</code></pre>
* cat <filename>
Cat the given file within the result folder
e.g. python curate.py --latest 1 cat results/report.txt


h3. Available properties 


There is an ever growing number of properties. You can add to these by editing the results node in source:Tools/analysis/config_defaults.yml, or add your own in your Tools/analysis/config.yml

The results yaml node supports:
* xpaths for extracting properties from xml files in results
* regexes for extracting text properties from files in results
* yaml keys for extracting properties from yaml files
* regexes for extracting properties from result names
* mercurial formatter patterns for extracting properties from mercurial build numbers
* python expressions for building results from combinations of other results

Available properties at time of writing:

* total: Total simulation time
* sites: Number of fluid sites
* images_count: Number of images generated
* snapshots_count: Number of snapshots generated
* domain_decomposition: Domain decomposition time
... many other timers, with keys as listed in [[ReportFiles]] ...
* steps: Total number of simulation steps
* changeset: mercurial revision number
* block_count: number of blocks in geometry
* sites_per_block: number of sites in geometry
* total_tests: for unit testing job, number of tests run
* failing_tests:  for unit testing job, number of failing tests
* cores: number of cores
* build_type: cmake build type
* streaklines: were streaklines on?
* acceptance: Has the result been accepted
* gmy_fluid_site_count: fluid site count according to gmy file
* gmy_block_size: sites per block
* gmy_block_count: block count according to gmy file
* name: the run name
* report_created_timestamp: the unix timestamp when the run finished
* revision: local revision number for the changeset used by hemelb
* revision_date: date of the committing of the revision used
* branch: branch the revision was committed to
* velocity: site updates per second per core
* decomposition_velocity: sites allocated to a processor per second per core
* need_strategy: Whether the newer needs communication strategy is used ('list' or 'deal')
* read_velocity: sites read from the geometry file per core per second
* snapshot_velocity: sites written to a snapshot per core per second
* visualisation_velocity: sites written to image per core per second
* non_io: total time excluding setup and io
* setup: total time spent setting up the simulation
* sites_per_core: sites per core
* core_hours: number of core hours spent
* kau: number of kilo-allocation units spent
* cost: notional cost to the research council of the job on hector
* report_created: date and time of run completion
* geometry_type: 'old' or 'new'
*  solid_and_fluid_sites: total sites, including solid
* fluid_fraction: fraction of sites that are fluid according to hemelb
* gmy_fluid_fraction: fraction of sites that are fluid according to gmy file
* reading_group: number of cores in reading group
* type: job type (hemelb, unittest, regression)
* machine: machine name, e.g. hector or legion
* size: Voxel size in metres
* profile: profile name used, if available
* node_type: node type used on multi node-type machines

The yaml file supports properties which are defined differently in different cases, in the following way:

<pre><code>
optional_properties:
 'condition1, quoted python expression':
    <definitions>
 'condition2':
    <definitions>
</code></pre>

Behaviour is undefined if more than one condition is satisfied.

See example in source:Tools/analysis/test/fixtures/result_config_fixtures.yml

h3. Creating permanent reports 


As well as using curate display for creating quick result sets, you can define permanent reports, which are run accross your full results by doing
<pre><code>
python analysis.py
</code></pre>
This is an experimental feature, your mileage may vary.

The reports you make are defined in config_defaults.yml or config.yml
Each report comes out in the reports folder you configured, as a set of 'csv' files, one for each 'graph' you define in the report.
Graphs can be defined with multiple *dependent* and *independent* variables, multiple *curves*, and *select* options to select which things are plotted.

A given graph can be used in multiple reports, with filters being combined.
E.g.
<pre><code>
graphs:
    performance_versus_size:
        name: "Performance on ${machine} versus number of sites"
        select:
            type: hemelb
        dependent:
          - non_io_total
        independent:
            - sites
    performance_versus_cores:
        name: "Performance on ${machine} versus count of cores"
        select:
            type: hemelb
        dependent:
            - non_io_total
        independent:
            - cores
    sites_versus_voxel_size:
      name: "Number of sites versus voxel size"
      select:
          type: hemelb
      curves:
          - profile
      dependent:
          - sites
      independent:
          - size
            
reports:
  performance_on_planck:
    name: "Performance report for Planck"
    defaults:
      select:
        machine: planck
        acceptance: OK
      curves:
        - build_number
    graphs:
      performance_versus_cores:
        curves:
          - sites
      performance_versus_size:
        curves:
          - cores
  performance_on_oppenheimer:
    name: "Performance report for Oppenheimer"
    defaults:
      select:
        machine: oppenheimer
        acceptance: OK
      curves:
        - build_number
    graphs:
      performance_versus_cores:
        curves:
          - sites
      performance_versus_size:
        curves:
          - cores
      sites_versus_voxel_size:
        curves:
          - cores
</code></pre>
