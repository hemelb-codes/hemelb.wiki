h2. Trac Components 


The current list of components:

* C++ Code
* Python tools

is inadequate.

Proposed new components:

Have a component and a subcomponent.

For the main C++ code, the component will be the C++ code, and the subcomponent will be as follows, corresponding roughly to the namespace. [[Or | should it correspond exactly?]]

Subcomponents:
* visualisation
* steering
* lb
* geometry
* reporting
* configuration
* communication (net and topology)
* master
* io (io and extraction)
* tools (util, log, unittests, resources)


For the python tools, the subcomponents will be:

* setuptool
* parsers
* analysis
* fabric

Additional top-level component will be systems, with subcomponents:

* mercurial
* jenkins
* trac
* cmake
* store [[i.e. | stuff to do with storage of results]]

Additional top-level component will be writing, with subcomponents:

* grants [[proposals | for money]]
* papers 
* access [[proposals | for machine access]]
* talks

Additional top-level component is research, with subcomponents to be created per projects, currently:

* performance
* rheology
* validation
* cellmodel [[Mig's | cell-model coupling project]]
* magnetic [[Rupe's | magnetic delivery project]]

[HBC] Looks fine to me unless you think we should also add a top-level component dealing with research, i.e. doing certain runs in order to later create papers.

[[MOB] | @[HBC]] We need to decide whether the ticketing system is only for development or also for science. If we ever make HemeLB's trac public, we don't want to make our results accessible before they are published.

[JH] Should be for both science and dev. If we go open-source, we will need a separate trac instance for public development -- it is standard practice to have a seekrit ticketing instance for internal devs, which will be this instance, since I'm sure there's already much in these logs which we wouldn't want to publish. Similarly, we would need to start a new mercurial instance without any history if we go open. I have added new milestones per Hywel's suggestion.