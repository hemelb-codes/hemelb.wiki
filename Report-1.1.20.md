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
  * Met?
 * Write first implementation to import partitioned geometries (DG)
  * Not met.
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
 * Implement RBC I/O (GM) #721
  - Ongoing - design done, implementation and testing in progress
 * Implement signalling between virtual inlet and the cell controller (MA) #722 and #720
  - Ongoing
 * Correct bug on bending forces
  - Met
 * Literature review towards project follow up / application of the developed code (ALL).
  - Not met
 * Run simulations #712 (MB) - ignore bending
  - Ongoing
 * FREEZE: #691: Flow extensions (MB)
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA) 

1. LRI
 * FROZEN: Continue writing NM manuscript (MB)
   - not met
 * Write a Heme install guide for NM manuscript (MB)
   - not met
 * Automate setup-tool installation and link setuptools and CMake (MB)
   - not met

1. NHNN
 * Obtain higher resolution measurements from Chandra (DG)
 * Familiarise yourself with FabHemeLB and HemeLB. (RC)
 * Segmentation of new geometries from one patient using VMTKLab (or GIMIAS if VMTKLab becomes too problematic). (RC)
 * Decide on work in second half (DG,RC,US)
 * FREEZE: Run and analyze MCA simulations with better velocity inlets (DG)

1. MDT
 * Debug colloid simulations crashing for long runs / many particles (caching?) (SMS)
 * Clean up colloid code (SMS)

1. FSG
 * Fix barded ends in GTPase solver (MB)
 * Fix rho-based CPM update rule (MB)
 * FROZEN: Finish up paper with Ozzy (MB)

1. Other
 * Create project list for science hackathon (DG)
 * Book venue for science hackathon (DG)
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).
 * FREEZE: Jenkins setup tool unit tests (Merge back from octree once done.) (RN)
 * FREEZE: Jenkins fabric unit tests (DG)
 * FREEZE: Replace the copyright in HemeLB (all?)
 * FREEZE: Add LGPL

# Days Out
 * MA - one week
# Cooler
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.