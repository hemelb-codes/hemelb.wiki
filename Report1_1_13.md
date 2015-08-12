<!-- Name: Report1_1_13 -->
<!-- Version: 5 -->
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
 * Do quarterly report (RN,DG)
  * Not met. I arranged an extension to 20 May.
 * Finish CGAL port (RN)
  * Partially met.
 * Move the HitFinder and NodeClassification to worker threads. (RN)
  * Not met.
 * Automate installation of PPStee + Protopart integration using existing scripts. (DG)
  * Met.
 * Port installation procedure to CMake. (DG)
  * Partially met. (a few bugs remain but I'm trying to become more pro with CMake :).
 * Pass installation procedure to Rupert. (DG)
  * Not met. 
 * FREEZE: Try Numba to convert python to compiled code. (RN)
 * FREEZE: Convert Python to C++. (RN)
 * FROZEN: Write interface to load partitioned geometries back into Protopart (DG)
1. RBC
 * Review code to date (MB,GM)
  * Not met.
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA)
 * Move CI to ISD (MA)
  * Met.
 * Put together agenda for meeting (MB, TK)
  * Not met.
 * Check bug in Timm's sequential code (MA)
  * Not met.
 * #689: Create example simulation (GM)
  * Partially met.
 * #690: RBC buffer. Break into more tickets if required (GM, MA)
  * Met.
 * #691: Flow extensions (MB)
  * Not met.
 * #703: Updating geometrical origin of buffer (MA)
  * Partially met.
 * FROZEN: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * FROZEN: Write to Timm, if BFL extension is required (MB)
1. RBF
 * FROZEN: E-mail Maria Zuluaga about code not working (DG)
1. LRI 
 * Start writing manuscript (MB)
  * Met.
1. NHNN
 * Write tests for new velocity inlet functionality (DG)
  * Met.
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
 * Write simulation plan for testing of physical properties (SMS)
  * Not met.
1. FSG
 * Couple GTPase PDEs and CPM (MB)
  * Partially met.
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
 * Decide on version to manually push to CCPForge git (SMS)
  * Not met. 
* FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).
 * FREEZE: Jenkins setup tool unit tests (Merge back from octree once done.) (RN)
 * FREEZE: Jenkins fabric unit tests (DG)
 * FREEZE: Replace the copyright in HemeLB (all?)
 * FREEZE: Add LGPL


# Days Out
RWN 27/4 - 15/5

# Cooler
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)