<!-- Name: Goals1_1_7 -->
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
 * Preliminary plan for what file formats will be used (RN)
 * Sketch out new setup tool algorithm to iterate over triangles instead of points (RN).
 * Convert profile file format to a YML-based one (retaining backwards compatibility). (RN)
 * FREEZE: Write an initial implementation of the algorithm. (RN)
 * FREEZE: Write unit tests for this initial implementation. (RN)
 * FREEZE: Test consistency of fluid domains between old and new versions. (RN)
 * Confirm 12th of March is OK for face-to-face meet (DG)
1. RBC
 * Review code to date (MB)
 * Connect LBM and IBM (MA)
 * Migrate RBCs from core to core (MA)
 * Figure out which core owns which mesh nodes (MA)
 * Get up to speed with HemeLB (GM)
 * Decide on inlet initialisation algorithm (GM)
 * Prepare abstract ICCB'15 (MB)
 * FROZEN: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * FROZEN: Write to Timm, if BFL extension is required (MB)
1. RBF
 * Analyse simulations with corrected networks (MB)
 * FREEZE: E-mail Maria Zuluaga about code not working (MB)
1. LRI 
 * Write enquiry letter for Nature Methods manuscript (MB)
1. NHNN
 * Write tests and docs for new velocity inlet functionality (DG)
 * Optimise arbitrarily-shaped velocity inlet implementation (DG)
 * Prepare CoMPLEX seminar (DG)
 * FREEZE: Recommission Ohm (DG)
1. MDT
 * Implement basic periodic boundary conditions (SMS)
 * FREEZE: Validate forcing implementation with Poiseuille flow (SMS)
 * FREEZE: Add XML configuration of forcing (SMS, MB)
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 
1. FSG
 * Fix BCs GTPase PDEs (MB)
 * FROZEN: Finish up paper with Ozzy (MB)
1. EXA
 * FROZEN: Write interface to load partitioned geometries back into Protopart (DG)
 * Finish HemeLB ensemble paper (DG)
1. Other
 * Finish Paper Hackathon paper (DG)
 * DESCOPED: Prepare heterogeneous access document for the PRACE User Forum. (DG)
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Liase with UKCOMES to get a HemeLB repo created at !CCPForge (SMS)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).

# Days Out

# Cooler
 * PAUSED: HemeLB journal club (ALL)
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)
 * PAUSED: Configure Jenkins to use new CI machine (MB)