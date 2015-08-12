<!-- Name: Goals1_1_11 -->
<!-- Version: 4 -->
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
 * Code new setup tool algorithm to iterate over triangles instead of points in Python (RN).
  * Met.
 * Implement triangles sorting on high level octree nodes. (RN)
  * Met.
 * Implement worker thread creation for building detailed sub-trees. (RN)
  * Met.
 * Start serializing the detailed trees. (RN)
  * Met.
 * Automate installation of Protopart+PPStee (DG)
  * Not met.
 * FREEZE: convert python to C++
 * FROZEN: Write interface to load partitioned geometries back into Protopart (DG)
1. RBC
 * Review code to date (MB,GM)
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * FREEZE: Implement algorithm that figures out communication needs when a cell spans multiple processors (MA)
 * Move CI to ISD (MA)
 * Add HemeLB yaml jenkins config (MA,All) 
 * #688: Add inputs to read cell position and cell insertion from XML (GM)
 * #701: Create function to monitor/output rbc trajectories (GM) 
 * Put together agenda for meeting on May 14-15 (MB, TK)
 * Check bug in Timm's sequential code (MA)
 * FROZEN: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * FROZEN: Write to Timm, if BFL extension is required (MB)

1. RBF
 * FROZEN: E-mail Maria Zuluaga about code not working (DG)
1. LRI 
 * Start writing manuscript (MB)
1. NHNN
 * Write tests for new velocity inlet functionality (DG)
 * Run and analyze MCA simulations with better velocity inlets (DG)
 * FREEZE: Recommission Ohm (DG)
 * FREEZE: E-mail Maria Zuluaga about code not working (DG,MB)

1. MDT
 * Validate forcing implementation with Poiseuille flow (SMS)
 * Communicate biocolloid io routines (SMS,GM)
 * Clarify particle ownership for the colloids code (SMS)
 * FREEZE: Add XML configuration of forcing (SMS, MB)
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 
1. FSG
 * Couple GTPase PDEs and CPM (MB)
 * FROZEN: Finish up paper with Ozzy (MB)
1. Other
 * Design migration to GitHub (incl TRAC) (SMS)
 * Liase with UKCOMES to get a HemeLB repo created at !CCPForge (SMS)
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).

# Days Out
2.4.-13.4. vacation (SMS) 
7 days out (MA)
 4 days (DG, 2 days CW15, 2 days trip to NL) 

# Cooler
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)