<!-- Name: Goals1_1_12 -->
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
 * Review and add unit tests for the TriangleSorter and HitFinder. (DG)
 * Investigate OpenVDB. (RN)
 * Add unit tests for NodeClassifier. (RN)
 * Locate and resolve bug in NodeClassifier. (RN)
 * Move the HitFinder and NodeClassification to worker threads. (RN)
 * Automate installation of PPStee + Protopart integration using existing scripts. (DG)
 * Port installation procedure to CMake. (DG)
 * Pass installation procedure to Rupert. (DG) 
 * Try Number to convert python to compiled code. (RN)
 * FREEZE: Convert Python to C++. (RN)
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
 * TODO
1. LRI 
 * TODO
1. NHNN
 * Write tests for new velocity inlet functionality (DG)
 * Run and analyze MCA simulations with better velocity inlets (DG)
 * FREEZE: Recommission Ohm (DG)
 * FREEZE: E-mail Maria Zuluaga about code not working (DG,MB)

1. MDT
 * TODO
1. FSG
 * TODO
1. Other (TODO)
 * Design migration to GitHub (incl TRAC) (SMS)
 * Liase with UKCOMES to get a HemeLB repo created at !CCPForge (SMS)
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).

# Days Out

# Cooler
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)