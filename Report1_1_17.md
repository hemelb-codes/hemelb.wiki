<!-- Name: Report1_1_17 -->
<!-- Version: 2 -->
<!-- Author: schmie -->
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
  * Partially met.
 * Implement RBC I/O (GM) #721
  * Partially met. Class is done but not connected.
 * Implement signalling between virtual inlet and the cell controller (MA) #722 and #720
  Not met.
 * Correct bug found during Edinburgh Meeting (#714a, #717, #718, #719)
  Partially met.
 * BLOCKED: run simulations (MB) - blocked on bugs  
 * FREEZE: #691: Flow extensions (MB)
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA)
1. LRI
 * FROZEN: Continue writing NM manuscript (MB)
 * Write a Heme install guide for NM manuscript (MB)
  * Partially met.
 * Automate setup-tool installation and link setuptools and CMake (MB)
  * Not met.
1. NHNN
 * Extract waveforms from the patient specific TCD data, and provide a basic analysis of the flow properties of the five patients. (RC)
  * Met.
 * Obtain higher resolution measurements from Chandra (DG)
  * Partially met.
 * Familiarise yourself with FabHemeLB and HemeLB. (RC)
  * Not met.
 * Segmentation of new geometries from one patient using VMTKLab (or GIMIAS if VMTKLab becomes too problematic). (RC)
  * Partially met.
 * Begin on the introduction of the report/paper, explaining the motivation and background. (RC)
  * Met.
 * FREEZE: Run and analyze MCA simulations with better velocity inlets (DG)
 * Set up OSX platform for VMTKLab (SMS,DG)
  * Met.
1. MDT
 * Finish write up DSFD contribution (SMS)
  * Not met.
 * Prepare DSFD Slides (SMS)
  * Partially met.
 * Evaluate particle-particle interaction implementation strategies (SMS)
  * Not met.
 * Clean up colloid code (SMS)
  * Not met.
1. FSG
 * Fix barded ends in GTPase solver (MB)
  * Not met.
 * Extend CPM to work with irregular lattice sites (MB)
  * Met.
 * FROZEN: Finish up paper with Ozzy (MB)
1. Other
 * migration to GitHub (SMS)
  * Partially met.
 * Create project list for science hackathon (DG)
  * Not met.
 * Book venue for science hackathon (DG)
  * Not met.
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).
 * FREEZE: Jenkins setup tool unit tests (Merge back from octree once done.) (RN)
 * FREEZE: Jenkins fabric unit tests (DG)
 * FREEZE: Replace the copyright in HemeLB (all?)
 * FREEZE: Add LGPL

# Days Out
 * DG 1 day out
# Cooler
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.