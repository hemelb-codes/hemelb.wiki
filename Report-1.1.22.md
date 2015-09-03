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
 * Write interface to load partitioned geometries back into Protopart (DG)
 * Do quarterly report (RN)
 * Write first implementation to import partitioned geometries (DG)
 * Finish CGAL port (RN)
  ?
 * BLOCKED on port. Try Numba to convert python to compiled code. (RN)
 * FREEZE: Move the HitFinder and NodeClassification to worker threads. (RN)
 * FREEZE: Pass installation procedure to Rupert. (DG)
 * FREEZE: Convert Python to C++. (RN)
 * FREEZE: Code review velocity inlet branch (betterVinlets) (RN)
 * FREEZE: Q1 report, 20 May (RN, DG)

1. RBC
 * Review code to date (MB,GM)   
 * Implement RBC I/O (GM) #562
  - Implement Fixed data storage and add misc groups, etc. required for H5MD
  - Test above and H5MD metadata
 * Implement signalling between virtual inlet and the cell controller (MA) [#544](../issues/544)
 * Multiple cell drop points for same inlet [#556](../issues/556) (MA -> GM)
 * Run simulations (ticket number pending) (MB)
  - blocked on #564, #566 and #567
 * Create a unit test for the zeroth moment of the force is zero (MA)
 * Check order of forces and velocities in LB algorithm (MA/TK)
 * Check RBC deformation #564 (MB/TK)
 * ON HOLD: Investigate performance [#557](../issues/557) (MB/GM)
  - Default stencil changed to TWO_POINT #566
  - Vectorised version of `CalculateForceDistribution` implemented
 * FREEZE: Literature review towards project follow up / application of the developed code (ALL).
 * FREEZE: [#516](../issues/516): Flow extensions (MB)
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA) 

1. LRI
 * FROZEN: Continue writing NM manuscript (MB)
 * FROZEN: Write a Heme install guide for NM manuscript (MB)
 * FROZEN: Automate setup-tool installation and link setuptools and CMake (MB)

1. NHNN
 * Obtain higher resolution measurements from Chandra (DG)
 * Familiarise yourself with FabHemeLB and HemeLB. (RC)
 * Segmentation of new geometries from one patient using VMTKLab (or GIMIAS if VMTKLab becomes too problematic). (RC)
 * Decide on work in second half (DG,RC,US)
 * FREEZE: Run and analyze MCA simulations with better velocity inlets (DG)

1. MDT
 * Debug colloid simulations crashing for long runs / many particles (caching?) (SMS)
  - ONGOING
 * Clean up colloid code (SMS)
 * Thermal velocity added to colloids (SMS)
  - completed

1. FSG
 * FROZEN: Fix barded ends in GTPase solver (MB)
 * FROZEN: Fix rho-based CPM update rule (MB)
 * FROZEN: Finish up paper with Ozzy (MB)

1. Other
 * Create project list for science hackathon (DG)
 * Book venue for science hackathon (DG)
 * Finalize move to GitHub #558 (all)
 * Python virtualenv being investigated for setuptool installation (SMS)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).
 * FREEZE: Jenkins setup tool unit tests (Merge back from octree once done.) (RN)
 * FREEZE: Jenkins fabric unit tests (DG)
 * FREEZE: Replace the copyright in HemeLB (all?)
 * FREEZE: Add LGPL

# Days Out
 * Monday bank holiday (not Scotland :stuck_out_tongue:)
 * RN 5 days
# Cooler
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.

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
    * Write interface to load partitioned geometries back into Protopart (DG)
        * Not met.
    * Do quarterly report (RN)
        * Met. Da capo 
    * Write first implementation to import partitioned geometries (DG)
        - In progress.
        - Simplification/Refactoring of domain decomposition code
            - Move geometry dependent code out of domain decompostion
            - Merged back "Better v-inlets"
    * Finish CGAL port (RN)
        - In progress
    * BLOCKED on port. Try Numba to convert python to compiled code. (RN)
    * FREEZE: Move the HitFinder and NodeClassification to worker threads. (RN)
    * FREEZE: Pass installation procedure to Rupert. (DG)
    * FREEZE: Convert Python to C++. (RN)

1. RBC
    * Review code to date (MB,GM)   
    * FREEZE: Implement RBC I/O (GM) #562
        - FREEZE: Implement Fixed data storage and add misc groups, etc. required for H5MD
        - FREEZE: Test above and H5MD metadata 
    * #572 Investigate performance with multiple RBCs (GM)
        - ONGOING (Does run)
    * FREEZE: Implement signalling between virtual inlet and the cell controller (MA) [#544](../issues/544)
    * Multiple cell drop points for same inlet [#556](../issues/556) (MA)
        - Met.
    * #573 Find bug re cell placement offset. (MA)
        
    * Run simulations (ticket number pending) (MB)
        - blocked on #564, #566 and #567
    * Investigate performance [#557](../issues/557) (MB)
        - Default stencil changed to TWO_POINT #566
  - Vectorised version of `CalculateForceDistribution` implemented
 * FREEZE: Literature review towards project follow up / application of the developed code (ALL).
 * FREEZE: [#516](../issues/516): Flow extensions (MB)
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA) 

1. LRI
 * FROZEN: Continue writing NM manuscript (MB)
 * FROZEN: Write a Heme install guide for NM manuscript (MB)
 * FROZEN: Automate setup-tool installation and link setuptools and CMake (MB)

1. NHNN
 * Obtain higher resolution measurements from Chandra (DG)
 * Familiarise yourself with FabHemeLB and HemeLB. (RC)
 * Segmentation of new geometries from one patient using VMTKLab (or GIMIAS if VMTKLab becomes too problematic). (RC)
 * Decide on work in second half (DG,RC,US)
 * FREEZE: Run and analyze MCA simulations with better velocity inlets (DG)

1. MDT
 * Debug colloid simulations crashing for long runs / many particles (caching?) (SMS)
  - ONGOING
 * Clean up colloid code (SMS)
 * Thermal velocity added to colloids (SMS)
  - completed

1. FSG
 * FROZEN: Fix barded ends in GTPase solver (MB)
 * FROZEN: Fix rho-based CPM update rule (MB)
 * FROZEN: Finish up paper with Ozzy (MB)

1. Other
 * Create project list for science hackathon (DG)
 * Book venue for science hackathon (DG)
 * Finalize move to GitHub #558 (all)
 * Python virtualenv being investigated for setuptool installation (SMS)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).
 * FREEZE: Jenkins setup tool unit tests (Merge back from octree once done.) (RN)
 * FREEZE: Jenkins fabric unit tests (DG)
 * FREEZE: Replace the copyright in HemeLB (all?)
 * FREEZE: Add LGPL

# Days Out
 * Monday bank holiday (not Scotland :stuck_out_tongue:)
 * RN 5 days
# Cooler
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.