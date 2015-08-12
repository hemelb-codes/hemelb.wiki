<!-- Name: Report1_1_15 -->
<!-- Version: 3 -->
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
 * Design a format and mechanism to exchange partitioning data between Protopart and HemeLB (DG)
 * Do quarterly report (RN,DG)
  * Partially met.
 * FREEZE: Finish CGAL port (RN)
 * FREEZE: Try Numba to convert python to compiled code. (RN)
 * FREEZE: Move the HitFinder and NodeClassification to worker threads. (RN)
 * FREEZE: Pass installation procedure to Rupert. (DG)
 * FREEZE: Convert Python to C++. (RN)
 * FREEZE: Code review velocity inlet branch (betterVinlets) (RN)
 * FREEZE: Q1 report, 20 May (RN, DG)
1. RBC
 * Review code to date (MB,GM) 
  * Patially met.
 * Check bug in Timm's sequential code (MA)
  * Met. Does not exist in RBC branch.
 * #708: Design RBC I/O (GM, all)
  * Partially met. Wiki page created with various formats. Design decision pending.
 * #704: Grow buffer (MA)
  * Met. 
 * #709 Add UUID for cells by boost (MA) 
  * Met.
 * NEW: #706 Make virtual and physical cells interact (Node/Node) (MA)
 * NEW: Assess requirements for visual output (MA,GM,MB)
 * FREEZE: #691: Flow extensions (MB)
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA)
 * DESCOPE: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * DESCOPE: Write to Timm, if BFL extension is required (MB)
1. RBF
 * FROZEN: E-mail Maria Zuluaga about code not working (DG)
1. LRI
 * Integrate skeletonisation and model reconstruction into NM Matlab app (MB)
  * Met.
 * FROZEN: Continue writing NM manuscript (MB)
1. NHNN
 * Run and analyze MCA simulations with better velocity inlets (DG)
 * FREEZE: Recommission Ohm (DG)
1. MDT
 * Complete colloid unit tests for boundary conditions (SMS)
  * Met.
 * Write up DSFD contribution/ evaluation runs (SMS)
  * Partially met.
 * Clean up colloid code (SMS)
  * Not met.
1. FSG
 * Get PDE solution in to CPM update rules via CellData (MB)
  * Partially met.
 * BLOCKED: Couple GTPase PDEs and CPM (MB)
 * FROZEN: Finish up paper with Ozzy (MB)
1. Other
 * Test migration to GitHub (SMS)
  * Partially met. 
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).
 * FREEZE: Jenkins setup tool unit tests (Merge back from octree once done.) (RN)
 * FREEZE: Jenkins fabric unit tests (DG)
 * FREEZE: Replace the copyright in HemeLB (all?)
 * FREEZE: Add LGPL

# Days Out

# Cooler
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)