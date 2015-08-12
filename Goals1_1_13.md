<!-- Name: Goals1_1_13 -->
<!-- Version: 5 -->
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
 * Do quarterly report
 * Finish CGAL port
 * Move the HitFinder and NodeClassification to worker threads. (RN)
 * Automate installation of PPStee + Protopart integration using existing scripts. (DG)
 * Port installation procedure to CMake. (DG)
 * Pass installation procedure to Rupert. (DG) 
 * FREEZE: Try Numba to convert python to compiled code. (RN)
 * FREEZE: Convert Python to C++. (RN)
 * FROZEN: Write interface to load partitioned geometries back into Protopart (DG)
1. RBC
 * Review code to date (MB,GM)
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA)
 * Move CI to ISD (MA)
 * Put together agenda for meeting (MB, TK)
 * Check bug in Timm's sequential code (MA)
 * #689: Create example simulation (GM)
 * #690: RBC buffer. Break into more tickets if required (GM, MA)
 * #703: Update origin of buffer as particles are advected/teleported in
 * #691: Flow extensions (MB)
 * FROZEN: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * FROZEN: Write to Timm, if BFL extension is required (MB)
1. RBF
 * TODO
1. LRI 
 * TODO
1. NHNN
 * Write tests for new velocity inlet functionality (DG)
 * Run and analyze MCA simulations with better velocity inlets (DG)
 * FREEZE: Recommission Ohm (DG)
 * FREEZE: E-mail Maria Zuluaga about code not working (DG,MB)
1. MDT
 * Fix Colloid boundary conditions (SMS)
 * Complete colloid unit tests for boundary conditions (SMS)
 * Clean up colloid code (SMS)
 * Write simulation plan for testing of physical properties (SMS)
1. FSG
 * TODO
1. Other (TODO)
 * Design migration to GitHub (incl TRAC) (SMS)
 * Liase with UKCOMES to get a HemeLB repo created at !CCPForge (SMS)
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).

# Days Out
RWN 27/4 - 15/5

# Cooler
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)