<!-- Name: Report1_1_5 -->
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

# Goals
1. RBC
 * Review and submit quarterly report (all)
  * Met
 * Review code to date (MB)
  * Not met.
 * DESCOPE: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * DESCOPE: Write to Timm, if BFL extension is required (MB)
 * NEW: Setup triangle under linear velocity field (MA)
  * Met.
 * NEW: Add particle-wall interaction model (MA)
  * Met
 * NEW: Add particle-particle interaction model (MA)
  * Met
 * REMOVED: Setup test tetrahedron in laminar flow (MA)
 * REMOVED: Write tests for previous (MA)
 * NEW: Put together agenda (MB)
  * Met
1. RBF
 * FREEZE: E-mail Maria Zuluaga about code not working (MB)
 * Run simulations for ophthalmologists in Boston (MB)
  * Met
 * Contribute to abstract presenting previous results (MB)
  * Met
1. LRI 
 * Design Nature Methods manuscript (MB)
  * Met.
1. NHNN
 * FREEZE: Follow up with John Whittle
 * FREEZE: Recommission Ohm (DG)
 * Complete input file creation functionality for velocity inlets (DG)
  * Met
 * Debug arbitrarily-shaped velocity inlet implementation (DG)
  *  Partially met (up to three cores, crashing with more cores).
1. MDT
 * NEW: Study what has been done as part of RBC and define next steps (SMS, MA)
  * Met.
 * FREEZE: Validate forcing implementation with Poiseuille flow (SMS)
 * FREEZE: Add XML configuration of forcing (SMS, MB)
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 
1. FSG
 * Set up example simulation for paper with Ozzy (MB)
  * Met.
 * Fix filopodia growth in MSM_CPM code (MB)
  * Met.
1. EXA
 * Write interface to load partitioned geometries back into Protopart (DG)
  * Partially met.
 * First draft of HemeLB ensemble paper (DG)
  * Met.
1. Other
 * Prepare FabSim demo for 2020 Science meeting. (DG)
  * Met.
 * Review JoCS paper. (DG)
  * Met.
 * Review/comment on multiscale book chapter. (DG)
  * Met.
 * DESCOPED: Prepare heterogeneous access document for the PRACE User Forum. (DG)
 * Write WP5 and WP6 for CoE proposal (DG)
  * Met.
 * Set up PRACE symposium website (DG)
  * Met.
 * Prepare UKCOMES talk (DG)
  * Met.
 * Prepare Force 2015 slides (DG)
  * Met.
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
