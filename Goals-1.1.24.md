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
    * Write code to read in HGA slices and populate MoveData structure. (DG)
    * Test new decomposition code with 4cube geometry and watch it crash/not work. Formulate new goals based on outcome. (DG)
    * Finish CGAL port (RN)
    * BLOCKED on port. Try Numba to convert python to compiled code. (RN)
    * FREEZE: Move the HitFinder and NodeClassification to worker threads. (RN)
    * FREEZE: Pass installation procedure to Rupert. (DG)
    * FREEZE: Convert Python to C++. (RN)

1. RBC
    * Review code to date (MB,GM)
        - Review 2-point stencil stuff. Pull request 583.
    * Implement RBC I/O (GM) [#562](../issues/562)
        - Implement Fixed data storage and add misc groups, etc. required for H5MD
        - Test above and H5MD metadata
    * [#572](../issues/572) Test performance with multiple RBC's (GM)
        - ON HOLD.
    * Validate two-point stencil (MA)
        - Add a ticket and document how to reproduce the failure.
    * Communicate cells from node to node by MPI
        - Was: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
    * Correctly implement cell-wall forces [#588](../issues/588) (MA)
    * Talk to ARCHER people re end date (MB)
    * FREEZE: Implement signalling between virtual inlet and the cell controller (MA) [#544](../issues/544)
    * FREEZE: Literature review towards project follow up / application of the developed code (ALL).
        - Miguel and Timm meeting at end of October to discuss follow up
    * FREEZE: [#516](../issues/516): Flow extensions (MB)
    * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA) 

1. LRI
    * eLife paper (MB)
    * FROZEN: Continue writing NM manuscript (MB)
    * FROZEN: Write a Heme install guide for NM manuscript (MB)
    * FROZEN: Automate setup-tool installation and link setuptools and CMake (MB)

1. NHNN
    * Install HemeLB setup tool at Brunel (DG)
    * Generate reduced resolution geometries (DG)
    * Do smaller runs (DG)
    * Analyse production simulation (DG)
    * Address file velocity iolet stretching/compressing bug (DG)

1. MDT
    * Debug colloid simulations crashing for long runs / many particles (caching?) (SMS)
    * Clean up colloid code (SMS)
    * NEW GOAL: Evaluate random force component (SMS)
    * NEW GOAL: Write up progress (SMS)

1. FSG
    * FROZEN: Fix barded ends in GTPase solver (MB)
    * FROZEN: Fix rho-based CPM update rule (MB)
    * FROZEN: Finish up paper with Ozzy (MB)

1. Other
    * LB3D profiling (SMS) 
    * LB3D release paper draft (SMS)
    * Workflow test case (SMS/RR)
    * Update Fabric infrastructure to use git (RR with help from others)
    * What to do with the regression test? (GA)
    * Python virtualenv being investigated for setuptool installation (SMS)
    * Review documentation policies (GA/RR)
        - Policies written down for README files
    * FREEZE: Executable documentation (GA)
    * FREEZE: Jenkins fabric unit tests (DG)
    * Setuptool unit tests (MB)
    * FREEZE: Replace the copyright in HemeLB (all?)
    * FREEZE: Add LGPL

# Days Out
    * 9/10 (GA) 

# Cooler
    * PAUSED: Reconfigure diffTest to remove numerical instability at iolets. (MB)
        - if the difftest is run for longer than the 15000 iterations in the test then it will eventually crash :-/
