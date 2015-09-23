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
    * Write a function to load ASCII files into protopart (DG)
         - Met.
    * DESCOPED/BROKEN UP: Write first implementation to import partitioned geometries (DG)
    * Write code to slice .HGA files for trivial parallel processing. (DG)
         - Met.
    * Write code to extract site coordinates from local site and block IDs. (DG)
    * NEXT SPRINT: Write code to read in HGA slices and populate MoveData structure. (DG)
    * NEXT SPRINT: Test new decomposition code with 4cube geometry and watch it crash/not work. Formulate new goals based on outcome. (DG)
    * Finish CGAL port (RN)
        - In progress
    * BLOCKED on port. Try Numba to convert python to compiled code. (RN)
    * FREEZE: Move the HitFinder and NodeClassification to worker threads. (RN)
    * FREEZE: Pass installation procedure to Rupert. (DG)
    * FREEZE: Convert Python to C++. (RN)

1. RBC
    * Review code to date (MB,GM)
    * Check that unit tests fail with different non-templated stencils (GM)
        - possibly related to [#575](../issues/575)
    * Implement RBC I/O (GM) [#562](../issues/562)
        - Implement Fixed data storage and add misc groups, etc. required for H5MD
        - Test above and H5MD metadata
    * [#572](../issues/572) Test performance with multiple RBC's (GM)
        - ON HOLD
    * Run simulations (ticket number still pending) (MB)
        - [#564](../issues/564), [#566](../issues/566), [#573](../issues/573) closed
        - blocked in [#575](../issues/575)
        - ONGOING
    * Validate RBC deformation [#575](../issues/575) (MB)
        - "crumpling problem"
        - add tests for template cell not being modified, cell recovering to original shape, preserving incompressibility (volume reduced), potential issues due to implementing Timm's (velocity) caching/ordering?
    * Prepare conference presentation (MB)
        - ONGOING
    * FREEZE: Implement signalling between virtual inlet and the cell controller (MA) [#544](../issues/544)
    * FREEZE: Literature review towards project follow up / application of the developed code (ALL).
    * FREEZE: [#516](../issues/516): Flow extensions (MB)
    * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
    * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA) 

1. LRI
    * FROZEN: Continue writing NM manuscript (MB)
    * FROZEN: Write a Heme install guide for NM manuscript (MB)
    * FROZEN: Automate setup-tool installation and link setuptools and CMake (MB)

1. NHNN
    * Run full velocity simulation with Rachel's geometry (DG)
        - Met. It crashed, and a simulation with 75% velocity also crashed. More investigation required...
    * NEXT SPRINT: Analyze full geometry velocity snapshot at step 142000 for anomalies. (DG)
    * NEXT SPRINT: Propose a solution to the instability problem based on the analysis. (DG)

1. MDT
    * Debug colloid simulations crashing for long runs / many particles (caching?) (SMS)
        - ONGOING
    * Clean up colloid code (SMS)
        - ONGOING
    * Thermal velocity added to colloids (SMS)
       - completed
    * Investigate particle-particle interactions (SMS)

1. FSG
    * FROZEN: Fix barded ends in GTPase solver (MB)
    * FROZEN: Fix rho-based CPM update rule (MB)
    * FROZEN: Finish up paper with Ozzy (MB)

1. Other
    * FREEZE: Finalize move to GitHub [#558](../issues/558) (all)
    * Python virtualenv being investigated for setuptool installation (SMS)
        * ONGOING
    * FREEZE: List CI related maintenance tasks (all)
    * FREEZE: Jenkins fabric unit tests (DG)
    * FREEZE: Replace the copyright in HemeLB (all?)
    * FREEZE: Add LGPL

# Days Out
    * Friday 11/9, Monday 14/9 (MA)
    * 3-day conference (DG)
    * Friday 18/9, Monday 21/9 (GM)

# Cooler
    * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
