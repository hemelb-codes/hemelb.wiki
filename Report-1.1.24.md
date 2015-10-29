# Legend
* FSG: Vascular remodelling (FSG) (MB)
* MDT paper
* NHNN: NHNN clinical validation (DG)
* RBF: Retinal blood flow project with ophthalmologists
* C2: CER2EBRAL - PAUSED
* LRI: Collaboration
* EXA: CRESTA related stuff.
* RBC: ARCHER project, adding deformable particles
* GIG: Grids in grids (setup tool eCSE project)

# Goals
1. GIG
    * Write tests for partitioning analysis tool (DG)
      Not met.
    * Write code to read in HGA slices and populate MoveData structure. (DG)
      Not met.
    * Test new decomposition code with 4cube geometry and watch it crash/not work. Formulate new goals based on outcome. (DG)
        -not met.
    * Finish CGAL port (RN)
        - Ongoing
    * BLOCKED on port. Try Numba to convert python to compiled code. (RN)
        - possibly descope (couple of weeks work)
    * FREEZE: Move the HitFinder and NodeClassification to worker threads. (RN)
    * FREEZE: Pass installation procedure to Rupert. (DG)
    * FREEZE: Convert Python to C++. (RN)
    * Update fabric for NBC (RN)
    * Document HemeLB-debugger (RN)
    * Test debugger on Linux (SMS)
    * Meeting in December (ALL)

1. RBC
    * Review code to date (MB,GM)
        - Review 2-point stencil stuff. Pull request [#583](../pulls/583).
        - met
    * Implement RBC I/O (GM) [#562](../issues/562)
        - misc H5MD groups created
        - more tests needed
        - met
        - NEW GOAL: Find out why valgrind reports invalid mem access / Circle in HDF bug (?!?)
    * [#572](../issues/572) Test performance with multiple RBC's (GM)
        - ON HOLD.
        - not met - REMOVE due to lack of time.
    * Validate two-point stencil (MA)
        - ongoing
        - move task to MB
        - Test against Colloid code
    * Communicate cells from node to1 node by MPI
        - Was: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
        - met/FREEZE
    * NEW GOAL: Velocity interpolation and force spreading (MA)
    * Correctly implement cell-wall forces [#588](../issues/588) (MA)
        - met
    * Talk to ARCHER people re end date (MB)
        - not met
    * FREEZE: Implement signalling between virtual inlet and the cell controller (MA) [#544](../issues/544)
    * FREEZE: Literature review towards project follow up / application of the developed code (ALL).
        - Miguel and Timm meeting at end of October to discuss follow up
    * REMOVE on technically not needed: [#516](../issues/516): Flow extensions (MB)
    * Implement algorithm that figures out communication needs when a cell spans multiple processors (MA) 
      - met
1. LRI
    * eLife paper (MB)
    * FROZEN: Continue writing NM manuscript (MB)
    * FROZEN: Write a Heme install guide for NM manuscript (MB)
    * FROZEN: Automate setup-tool installation and link setuptools and CMake (MB)

1. NHNN
    * Install HemeLB setup tool at Brunel (DG)
      - not met.
    * Generate reduced resolution geometries (DG)
      - met.
    * Do smaller runs (DG)
      - met.
    * Analyse production simulation (DG)
      - not met.
    * Address file velocity iolet stretching/compressing bug (DG)
      - partially met - compression done, stretching to be addressed.

1. MDT
    * Debug colloid simulations crashing for long runs / many particles (caching?) (SMS)
      - partially met. Include long serial run
    * Clean up colloid code (SMS)
      - ongoing
    * Evaluate random force component (SMS)
      - ongoing 
    * Write up progress (SMS)
      - ongoing

1. FSG
    * FROZEN: Fix barded ends in GTPase solver (MB)
    * FROZEN: Fix rho-based CPM update rule (MB)
    * FROZEN: Finish up paper with Ozzy (MB)

1. Other
    * LB3D 7.1 profiling (SMS)
      - met - Up to Peta-scale runs  
    * LB3D release paper draft (SMS)
      - ongoing
    * Workflow test case (SMS/RR)
    * Update Fabric infrastructure to use git (RR with help from others)
        - mostly met
    * What to do with the regression test? (GA)
        - met
    * Python virtualenv being investigated for setuptool installation (SMS)
    * Review documentation policies (GA/RR)
        - Policies written down for README files
        - ONGOING
    * FREEZE: Executable documentation (GA)
    * FREEZE: Jenkins fabric unit tests (DG)
    * Setuptool unit tests (MB)
    * FREEZE: Replace the copyright in HemeLB (all?)
        - RN suggests to replace with reference to AUTHORS.txt and LICENSE.txt
    * FREEZE: Add LGPL

# Days Out
* 26/10-30/10 (GA) 

# Cooler
* PAUSED: Reconfigure diffTest to remove numerical instability at iolets. (MB)
    - if the difftest is run for longer than the 15000 iterations in the test then it will eventually crash :-/
