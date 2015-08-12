<!-- Name: Goals1_1_10 -->
<!-- Version: 1 -->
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
 * Implement triangles sorting on high level octree nodes. (RN)
 * Implement worker thread creation for building detailed sub-trees. (RN)
 * Start serializing the detailed trees. (RN)
 * Automate installation of Protopart+PPStee (DG)
 * Review and clean up Protopart code (DG)
 * FREEZE: convert python to C++
 * FROZEN: Write interface to load partitioned geometries back into Protopart (DG)
1. RBC
 * Review code to date (MB)
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA)
 * Move CI to ISD (MA)
 * Send/Receive new SSH keys (MA, All)
 * Prepare Q2 report (MB)
 * Add inputs to read cell position and cell insertion from XML (GM)
 * Create function to monitor/output rbc trajectories (GM) 
 * Put together agenda for meeting on May 14-15 (MB, TK)
 * Check bug in Timm's sequential code (MA)
 * FROZEN: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * FROZEN: Write to Timm, if BFL extension is required (MB)
1. RBF
 * Implement feedback for EMBC conference paper (MB)
 * FROZEN: E-mail Maria Zuluaga about code not working (DG)
1. LRI 
 * Plan manuscript writeup (MB)
 * Start writing manuscript (MB)
1. NHNN
 * Write tests for new velocity inlet functionality (DG)
 * Run and analyze MCA simulations with better velocity inlets (DG)
 * FREEZE: Recommission Ohm (DG)
 * FREEZE: E-mail Maria Zuluaga about code not working (DG,MB)

1. MDT
 * Update output framework / Python script (SMS)
 * Validate forcing implementation with Poiseuille flow (SMS)
 * Design biocolloid output strategy for large number of particles (SMS)
 * Clarify particle ownership for the colloids code (SMS)
 * FREEZE: Add XML configuration of forcing (SMS, MB)
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 
1. FSG
 * Couple GTPase PDEs and CPM (MB)
 * FROZEN: Finish up paper with Ozzy (MB)
1. Other
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Liase with UKCOMES to get a HemeLB repo created at !CCPForge (SMS)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).

# Days Out
 * 2 days away (DG)
 * 1 day away (RN)
 * 5 days away (MA)
 * 5 days away (GM) 

# Cooler
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)