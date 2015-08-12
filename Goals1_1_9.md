<!-- Name: Goals1_1_9 -->
<!-- Version: 7 -->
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
 * Code new setup tool algorithm to iterate over triangles instead of points in Python (RN).
 * FREEZE: convert python to C++
 * FREEZE: Write unit tests for this initial implementation. (RN)
 * FREEZE: Test consistency of fluid domains between old and new versions. (RN)
 * FROZEN: Write interface to load partitioned geometries back into Protopart (DG)
1. RBC
 * Review code to date (MB)
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * Implement algorithm that figures out communication needs when a cell spans multiple processors (MA)
 * Break particle inlet/outlet task into smaller components and create tickets (GM, MA, MB)
 * Implement *meta*-functional on top of current RBC force/energy computation so we cells can be faded in and out (MA)
 * Update CMake in pauli (and planck if it appears) (SMS)
 * Prepare Q2 report (MB).
 * Put together agenda for meeting on May 14-15 (MB, TK)
 * Check bug in Timm's sequential code (MA)
 * FROZEN: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * FROZEN: Write to Timm, if BFL extension is required (MB)
1. RBF
 * Write up EMBC conference paper (MB)
 * FREEZE: E-mail Maria Zuluaga about code not working (MB)
1. LRI 
 * Wait to hear about enquiry letter Nature Methods manuscript and plan forward(MB)
1. NHNN
 * Write tests for new velocity inlet functionality (DG)
 * Document new velocity inlet functionality (DG)
 * Run and analyze MCA simulations with better velocity inlets (DG)
 * FREEZE: Recommission Ohm (DG)
1. MDT
 * Update output framework / Python script (SMS)
 * Validate forcing implementation with Poiseuille flow (SMS)
 * Design biocolloid output strategy for large number of particles (SMS)
 * FREEZE: Add XML configuration of forcing (SMS, MB)
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 
1. FSG
 * Couple GTPase PDEs and CPM (MB)
 * FROZEN: Finish up paper with Ozzy (MB)
 * Send draft of previous paper to Derek (MB)
1. Other
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Liase with UKCOMES to get a HemeLB repo created at !CCPForge (SMS)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).

# Days Out
 * 3 days away (DG)
 * All but 2 days away (GM) 

# Cooler
 * PAUSED: HemeLB journal club (ALL)
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)
 * PAUSED: Configure Jenkins to use new CI machine (MB)