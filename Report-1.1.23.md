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
         - Partially met.
    * Write a function to load ASCII files into protopart (DG)
         - Met.
    * DESCOPED/BROKEN UP: Write first implementation to import partitioned geometries (DG)
    * Write code to slice .HGA files for trivial parallel processing. (DG)
         - Met.
    * Write code to extract site coordinates from local site and block IDs. (DG)
         - Met. (Does compile) 
    * NEXT SPRINT: Write code to read in HGA slices and populate MoveData structure. (DG)
    * NEXT SPRINT: Test new decomposition code with 4cube geometry and watch it crash/not work. Formulate new goals based on outcome. (DG)
    * Finish CGAL port (RN)
        - In progress.
    * BLOCKED on port. Try Numba to convert python to compiled code. (RN)
    * FREEZE: Move the HitFinder and NodeClassification to worker threads. (RN)
    * FREEZE: Pass installation procedure to Rupert. (DG)
    * FREEZE: Convert Python to C++. (RN)

1. RBC
    * Review code to date (MB,GM)
        - Not met.
    * Implement RBC I/O (GM) [#562](../issues/562)
        - Implement Fixed data storage and add misc groups, etc. required for H5MD
            - Partially met.
        - Test above and H5MD metadata
            - Not met.
    * [#572](../issues/572) Test performance with multiple RBC's (GM)
        - ON HOLD.
    * Validate RBC deformation [#575](../issues/575) (MB)
        - "crumpling problem"
        - add tests for template cell not being modified, cell recovering to original shape, preserving incompressibility (volume reduced), potential issues due to implementing Timm's (velocity) caching/ordering?
        - related to different stencil types
        - Met.
    * NEW GOAL: Validate two-point stencil (MA)
    * Prepare conference presentation (MB)
        - Met.
    * FREEZE: Implement signalling between virtual inlet and the cell controller (MA) [#544](../issues/544)
    * FREEZE: Literature review towards project follow up / application of the developed code (ALL).
        - Miguel and Timm meeting at end of October to discuss follow up
    * FREEZE: [#516](../issues/516): Flow extensions (MB)
    * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
    * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA) 

1. LRI
    * eLife paper (MB)
        - Partially met.
    * FROZEN: Continue writing NM manuscript (MB)
    * FROZEN: Write a Heme install guide for NM manuscript (MB)
    * FROZEN: Automate setup-tool installation and link setuptools and CMake (MB)

1. NHNN
    * Run full velocity simulation with Rachel's geometry (DG)
        - Met. Bug located (Scaling of velocity BC input with simulation time).
    * Analyze full geometry velocity snapshot at step 142000 for anomalies. (DG)
        - Met.
    * Propose a solution to the instability problem based on the analysis. (DG)
        - Met.
    * NEW GOAL: Analyse production simulation (DG)
        - Not met.

1. MDT
    * Debug colloid simulations crashing for long runs / many particles (caching?) (SMS)
        - Not met.
    * Clean up colloid code (SMS)
        - In progress. 
    * Thermal velocity added to colloids (SMS)
       - Met.
    * NEW GOAL: Evaluate random force component (SMS)
    * NEW GOAL: Write up progress (SMS)
    * Investigate particle-particle interactions (SMS)
       - Met.

1. FSG
    * FROZEN: Fix barded ends in GTPase solver (MB)
    * FROZEN: Fix rho-based CPM update rule (MB)
    * FROZEN: Finish up paper with Ozzy (MB)

1. Other
    * LB3D profiling (SMS) 
        - In progress
    * LB3D release paper draft (SMS)
        - In progress
    * Workflow test case (SMS/RR)
        - In progress
    * Finalize move to GitHub [#558](../issues/558) (all)
        - Met :octocat: 
    * Python virtualenv being investigated for setuptool installation (SMS)
        - ONGOING
    * Review documentation policies (GA/RR)
        - try to get the doxygen to work
            - Not a priority.
    * FREEZE: Jenkins fabric unit tests (DG)
    * Setuptool unit tests (MB)
        - Partially met.
    * FREEZE: Replace the copyright in HemeLB (all?)
    * FREEZE: Add LGPL

# Days Out
    * 9/10 (GA) 

# Cooler
    * PAUSED: Reconfigure diffTest to remove numerical instability at iolets. (MB)
        - if the difftest is run for longer than the 15000 iterations in the test then it will eventually crash :-/
