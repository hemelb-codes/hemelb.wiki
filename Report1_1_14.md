<!-- Name: Report1_1_14 -->
<!-- Version: 3 -->
<!-- Author: miguel -->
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
 * FREEZE: Do quarterly report (RN,DG)
 * FREEZE: Finish CGAL port (RN)
 * FREEZE: Move the HitFinder and NodeClassification to worker threads. (RN)
 * Automate installation of PPStee + Protopart integration using existing scripts. (DG)
  * Met.
 * Port installation procedure to CMake. (DG)
  * Met.
 * FREEZE: Pass installation procedure to Rupert. (DG)
 * FREEZE: Try Numba to convert python to compiled code. (RN)
 * FREEZE: Convert Python to C++. (RN)
 * Write interface to load partitioned geometries back into Protopart (DG)
  * Not met.
 * NEW: Design a format and mechanism to exchange partitioning data between Protopart and HemeLB (DG)
 * FREEZE: Code review velocity inlet branch (betterVinlets) (RN)
 * FREEZE: Q1 report, 20 May (RN, DG)
1. RBC
 * Review code to date (MB,GM)
  * Partially met.
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA)
 * Put together agenda for meeting (MB, TK)
  * Met.
 * Check bug in Timm's sequential code (MA)
  * Not met.
 * #689: Create example simulation (GM)
  * Met.
 * NEW: #708: Design RBC I/O (GM, all)
 * FREEZE: #691: Flow extensions (MB)
 * #703: Updating geometrical origin of buffer (MA)
  * Met.
 * NEW: #704: Grow buffer (MA)
 * FROZEN: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * FROZEN: Write to Timm, if BFL extension is required (MB)
1. RBF
 * FROZEN: E-mail Maria Zuluaga about code not working (DG)
1. LRI
 * Integrate skeletonisation and model reconstruction into NM Matlab app (MB)
  * Partially met.
 * FROZEN: Continue writing NM manuscript (MB)
1. NHNN
 * Run and analyze MCA simulations with better velocity inlets (DG)
  * Not met.
 * FREEZE: Recommission Ohm (DG)
1. MDT
 * Fix Colloid boundary conditions (SMS)
  * Partially met.
 * Complete colloid unit tests for boundary conditions (SMS)
  * Partially met.
 * Clean up colloid code (SMS)
  * Not met.
 * Parametrisation test runs (SMS)
  * Not met.
 * Write simulation plan for testing of physical properties (SMS)
  * Not met.
1. FSG
 * Chaste ticket 2663: Generalise CellData to handle different data types (MB)
  * Met.
 * Get PDE solution in to CPM update rules via CellData (MB)
  * Partially met.
 * BLOCKED: Couple GTPase PDEs and CPM (MB)
 * FROZEN: Finish up paper with Ozzy (MB)
1. Other
 * Design migration to GitHub (incl TRAC) (SMS)
  * Met. 
 * Test migration to GitHub (SMS)
  * Not met.
 * Turn off Tomcat app on Pauli (SMS)
  * Met. 
 * Liase with UKCOMES to get a HemeLB repo created at !CCPForge (SMS)
  * Met. 
 * Decide on version to manually push to CCPForge git (SMS, MB)
  * Partially met. Get CCPForge git URL and push from MB's laptop.
 * Attend Team Science Workshop. (DG)
  * Met.
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).
 * FREEZE: Jenkins setup tool unit tests (Merge back from octree once done.) (RN)
 * FREEZE: Jenkins fabric unit tests (DG)
 * FREEZE: Replace the copyright in HemeLB (all?)
 * FREEZE: Add LGPL

# Days Out
 * RWN 27/4 - 15/5
 * MB 11/5 - 22/5

# Cooler
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)