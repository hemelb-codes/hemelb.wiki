<!-- Name: Report1_1_16 -->
<!-- Version: 2 -->
<!-- Author: mdavezac -->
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
  * not met
 * Design a format and mechanism to exchange partitioning data between Protopart and HemeLB (DG)
  * met
 * Do quarterly report (RN,DG)
  * met
 * Finish CGAL port (RN)
  * Partially met. A bit tricky coding.
 * BLOCKED on port. Try Numba to convert python to compiled code. (RN)
 * FREEZE: Move the HitFinder and NodeClassification to worker threads. (RN)
 * FREEZE: Pass installation procedure to Rupert. (DG)
 * FREEZE: Convert Python to C++. (RN)
 * FREEZE: Code review velocity inlet branch (betterVinlets) (RN)
 * FREEZE: Q1 report, 20 May (RN, DG)
1. RBC
 * Review code to date (MB,GM)   
 * #708: Design RBC I/O (GM, all)
  * Met.
 * Read and comment on Wiki (MA,MB)
  * Met. 
 * Review #703 Update buffer origin (MB)
  * Not met.
 * Review #705 Move cells from buffer to physical iolet (MB)
  * Not met.
 * #706 Make virtual and physical cells interact (Node/Node) (MA)
  * Partially met. Signal implementation to be discussed next week.
  * BLOCKED on signaling
 * Assess requirements for visual output (MA,GM,MB)
  * Met.
 * NEW GOAL: Correct bug found during Edinburgh Meeting
  * met
 * #712 Create visualisation (MB) 
   * Met
 * FREEZE: #691: Flow extensions (MB)
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA)
1. RBF
 * REMOVE: E-mail Maria Zuluaga about code not working (DG)
1. LRI
 * FROZEN: Continue writing NM manuscript (MB)
 * NEW GOAL: Couple Heme to NM App
1. NHNN
 * Run and analyze MCA simulations with better velocity inlets (DG)
   * not met
 * NEW GOAL: Supervise Rachel, Create a work-plan for her
 * FREEZE: Recommission Ohm (DG)
1. MDT
 * Write up DSFD contribution/ evaluation runs (SMS)
  * Partially met.
 * Clean up colloid code (SMS)
  * Met.
1. FSG
 * Get PDE solution in to CPM update rules via CellData (MB)
  * Met.
 * Couple GTPase PDEs and CPM (MB)
  * Met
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