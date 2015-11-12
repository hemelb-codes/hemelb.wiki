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
      * Not met (I'm having a few too many first-author manuscripts on my plate at the moment...)
    * Write code to read in HGA slices and populate MoveData structure. (DG)
      * Not met.
    * Test new decomposition code with 4cube geometry and watch it crash/not work. Formulate new goals based on outcome. (DG)
      * Not met.
    * Finish CGAL port (RN)
       - not met
    * BLOCKED on port. Try Numba to convert python to compiled code. (RN)
    * FREEZE: Move the HitFinder and NodeClassification to worker threads. (RN)
    * FREEZE: Pass installation procedure to Rupert. (DG)
    * FREEZE: Convert Python to C++. (RN)
    * Update fabric for NBC (RN)
        - met
    * Document HemeLB-debugger (RN)
        - met
    * Test debugger on Linux (SMS)
    * Meeting in December (ALL)

1. RBC
    * Review code to date (MB,GM)
    * Find out why valgrind reports invalid mem access / Circle in HDF bug (?!?)
        - not met
    * NEW GOAL: Check cell-cell cell-wall interactions in vascular network (MB)
    * DESCOPED: Validate two-point stencil (MB)
        - Add ticket for Test against Colloid code
    * MPI Velocity interpolation and force spreading (MA)
        - ongoing
    * Talk to ARCHER people re end date (MB)
        - not met
    * FREEZE: Implement signalling between virtual inlet and the cell controller (MA) [#544](../issues/544)
    * FREEZE: Literature review towards project follow up / application of the developed code (ALL).
        - Miguel and Timm meeting at end of October to discuss follow up
    * REMOVE on technically not needed: [#516](../issues/516): Flow extensions (MB)

1. LRI
    * eLife paper (MB)
         - met
    * FROZEN: Continue writing NM manuscript (MB)
    * FROZEN: Write a Heme install guide for NM manuscript (MB)
    * Automate setup-tool installation and link setuptools and CMake (MB)
        - ongoing

1. NHNN
    * Install HemeLB setup tool at Brunel (DG)
        - Met and exceeded, as I also documented the installation on the wiki. :)
    * Analyse production simulation (DG)
        - not met
    * Address file velocity iolet stretching/compressing bug (DG)
        - Met and exceeded, as I also fixed a unit test that was broken but not detected as such.

1. MDT
    * Debug colloid simulations crashing for long runs / many particles (caching?) (SMS)
        - met
    * Clean up colloid code (SMS)
        - met
    * Evaluate random force component (SMS)
        - met
    * Write up progress (SMS)
        - met
    * NEW GOAL: CREATE NEW GOALS AND PROFIT
        - not met (!)

1. FSG
    * Fix barded ends in GTPase solver (MB)
    * Fix rho-based CPM update rule (MB)
        - met
    * FROZEN: Finish up paper with Ozzy (MB)

1. Other
    * LB3D 7.1 profiling (SMS)
        - met
    * LB3D release paper draft (SMS)
        - met
    * NEW GOAL: create new goal
        - not met
    * Workflow test case (SMS/RR)
        - ongoing, notes on it...
    * Update Fabric infrastructure to use git (RR with help from others)
        - met
    * Python virtualenv being investigated for setuptool installation (SMS)
        - replace with Docker approach
    * Review documentation policies (GA/RR)
        - Policies written down for README files
        - ONGOING
    * FREEZE: Executable documentation (GA)
    * Jenkins fabric unit tests (DG)
        - not met
    * DESCOPE: Setuptool unit tests (MB)
        - octree branch (RN) has some tests, some passing. Descoping until octree branch merge.
    * FREEZE: Replace the copyright in HemeLB (all?)
        - RN suggests to replace with reference to AUTHORS.txt and LICENSE.txt
    * FREEZE: Add LGPL

# Days Out
    * 3 unplanned days out due to illness. (DG)

# Cooler
* PAUSED: Reconfigure diffTest to remove numerical instability at iolets. (MB)
    - if the difftest is run for longer than the 15000 iterations in the test then it will eventually crash :-/
