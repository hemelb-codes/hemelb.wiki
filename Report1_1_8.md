<!-- Name: Report1_1_8 -->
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
 * Preliminary plan for what file formats will be used (RN)
 * Sketch out new setup tool algorithm to iterate over triangles instead of points (RN).
 * Convert profile file format to a YML-based one (retaining backwards compatibility). (RN)
 * FREEZE: Write an initial implementation of the algorithm. (RN)
 * FREEZE: Write unit tests for this initial implementation. (RN)
 * FREEZE: Test consistency of fluid domains between old and new versions. (RN)

1. RBC
 * Review code to date (MB)
  * Partially met
 * Connect LBM and IBM (MA)
  * Met. Works in serial.
 * Migrate RBCs from core to core (MA)
  * Partially met. Talk to Derek.
 * Figure out which core owns which mesh nodes (MA)
  * Met.
 * Get up to speed with HemeLB (GM)
  * Met.
 * NEW: extend Cell object with method that checks whether Cell is inside a flow extension (flow extension locations will be loaded from XML file) (GM)
  * Met.
 * Decide on inlet initialisation algorithm. Discuss with Timm. (GM, all)
  * Not met. Redesign and implement.
 * Update CMake in HemeLB build machines (pauli, julian, planck) (SMS)
  * Partially met. Done in julian.
 * FROZEN: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * FROZEN: Write to Timm, if BFL extension is required (MB)
1. RBF
 * Plan EMBC conference paper (MB)
  * Met.
 * FREEZE: E-mail Maria Zuluaga about code not working (MB)
1. LRI 
 * Wait to hear about enquiry letter Nature Methods manuscript and plan forward(MB)
  * Met.
1. NHNN
 * Write tests for new velocity inlet functionality (DG)
  * Not met.
 * Document new velocity inlet functionality (DG)
  * Not met.
 * Prepare CoMPLEX seminar (DG)
  * Met.
 * Run and analyze MCA simulations with better velocity inlets (DG)
  * Partially met.
 * FREEZE: Recommission Ohm (DG)
1. MDT
 * Implement basic periodic boundary conditions (SMS)
  * Met.
 * Test existing biocolloid code (SMS)
  * Met.
 * Update output framework / Python script (SMS)
  * Partially met.
 * Create Workplan for publication for DSFD 15 (SMS)
  * Met.
 * FREEZE: Validate forcing implementation with Poiseuille flow (SMS)
 * FREEZE: Add XML configuration of forcing (SMS, MB)
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 
1. FSG
 * Couple GTPase PDEs and CPM (MB)
  * Partially met.
 * FROZEN: Finish up paper with Ozzy (MB)
1. EXA
 * FROZEN: Write interface to load partitioned geometries back into Protopart (DG)
1. Other
 * Finish Paper Hackathon paper (DG)
  * Met.
 * DESCOPED: Prepare heterogeneous access document for the PRACE User Forum. (DG)
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Liase with UKCOMES to get a HemeLB repo created at !CCPForge (SMS)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).

# Days Out
 * Working from home this sprint, at least during the first week. (DG)
 * Teaching at CoMPLEX 9-10 Feb (MB)
 * Holiday 11-24 Feb (MB)

# Cooler
 * PAUSED: HemeLB journal club (ALL)
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)
 * PAUSED: Configure Jenkins to use new CI machine (MB)
