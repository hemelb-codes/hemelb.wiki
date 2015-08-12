<!-- Name: Goals1_1_16 -->
<!-- Version: 1 -->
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
 * Finish CGAL port (RN)
 * Try Numba to convert python to compiled code. (RN)
 * FREEZE: Move the HitFinder and NodeClassification to worker threads. (RN)
 * FREEZE: Pass installation procedure to Rupert. (DG)
 * FREEZE: Convert Python to C++. (RN)
 * FREEZE: Code review velocity inlet branch (betterVinlets) (RN)
 * FREEZE: Q1 report, 20 May (RN, DG)
1. RBC
 * Review code to date (MB,GM) 
 * #708: Design RBC I/O (GM, all)
 * Read and comment on Wiki (MA,MB) 
 * Review #703 Update buffer origin (MB)
 * Review #705 Move cells from buffer to physical iolet (MB)
 * #706 Make virtual and physical cells interact (Node/Node) (MA)
 * Assess requirements for visual output (MA,GM,MB)
 * FREEZE: #691: Flow extensions (MB)
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA)
1. RBF
 * FROZEN: E-mail Maria Zuluaga about code not working (DG)
1. LRI
 * FROZEN: Continue writing NM manuscript (MB)
1. NHNN
 * Run and analyze MCA simulations with better velocity inlets (DG)
 * FREEZE: Recommission Ohm (DG)
1. MDT
 * Write up DSFD contribution/ evaluation runs (SMS)
 * Clean up colloid code (SMS)
1. FSG
 * Get PDE solution in to CPM update rules via CellData (MB)
 * BLOCKED: Couple GTPase PDEs and CPM (MB)
 * FROZEN: Finish up paper with Ozzy (MB)
1. Other
 * Test migration to GitHub (SMS)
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