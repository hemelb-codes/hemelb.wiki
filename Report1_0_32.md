<!-- Name: Report1_0_32 -->
<!-- Version: 2 -->
<!-- Author: miguel -->
# Legend
* FSG: Vascular remodelling (FSG) (MB, TK)
* MDT paper
* NHNN: NHNN clinical validation (DG)
* RBF: Retinal blood flow project with ophthalmologists
* C2: CER2EBRAL - PAUSED
* LRI: Collaboration
* EXA: CRESTA related stuff.

1. RBF
 * Install NifTK on your local machine. (MB,DG)
  * Not met.
 * Test the code they developed with the dataset in NifTK (MB)
  * Not met.
 * Report back to them (MB)
  * Not met.

1. LRI 
 * Work paper revision:
  * Write code to analyse convergence analysis runs (MB) 
   * Met. Found problem in original algorithm and had to rewrite.
  * Run convergence analysis (MB)
   * Met.
  * Write rebuttal for referee 2 (convergence analysis critic) (MB)
   * Partially met.
  * FREEZE: Write rebuttals for referees 3 and 4 (MB)
 
1. NHNN
 * Do a run with the new smoothed TCD velocity interpretations (DG, SMS)
  * Partially met.
 * Met up with Chandra and discuss next steps and possible publication (DG)
  * Met.
 * Refine automated TCD velocity and cardiac cycle extractor. (DG)
  * Not met.
 * FREEZE: Literature review, analyse gaps in the state-of-the-art (DG)

1. MDT
 * Implement unit tests for the components in the forcing implementation (SMS, MB)
  * Met.
 * FREEZE: Benchmark forcing implementation with Poiseuille flow (SMS)
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 

1. FSG
 * Prepare proof of concept simulation for Katie@Harvard (former CRUK) (MB)
  * Met.

1. EXA
 * Create large scale geometries for WP3 (bifurcation) (SMS)
  * Partially met. Done a cylinder first, working on bifurcation now.
 * Analyse stability and accuracy of results for 70M lattice site geometry (SMS)
  * Not met.
 * Run the 170M lattice site geometry (SMS)
  * Not met.
 * Create ANA-HPC poster (DG)
  * Met.
 * Prepare talk for EASC 2014 and the CRESTA Collaboration Meeting (DG)
  * Met.
 * FREEZE: Check sense in doing two-level decomposition (DG)
 * FREEZE: Implement base code for two-level decomposition (DG)
 * FREEZE: Write unit tests for two-level decomposition (DG)

=Other=
 * FREEZE: HemeLB journal club (ALL)
 * Set up push from Miguel's laptop to GitHub (MB)
  * Not met.
 * Run nano production runs (DG)
  * Partially met
 * Analyze nano production data (DG)
  * Partially met
 * Check TAB stuff (DG)
  * Met.
 * Write UCL Quarterly Report (SMS, DG)
  * Met.
 * Introduce Ulf to LB3D (SMS)
  * Met.

=Days Out=
 * Visit Ozzy, 1 Day (MB)
 * CW14, 3 Days (DG)
 * EASC & CRESTA meet, 4 Days (DG)
 * 2 extra days in this sprint.

=Cooler=
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Prepare 2014 publication plan.
 * PAUSED: Push next release to GitHub. (RN)
 * PAUSED: Work on cardiac electrophysiology project - analyse new data (MB)
 * PAUSED: software paper project
 * PAUSED: Optimisation project
 * PAUSED: Remove hemelb-dev top repository. First check things that can break: fabric, finding binary in regression test, Jenkins. (MB, RN, SMS)
 * PAUSED: Obtain numerical velocity TCD data (DG)
 * PAUSED: Configure Pascal for CI (MB)
 * PAUSED: Configure Jenkins to use new CI machine (MB)
 * PAUSED: (until entropy's hg version is updated): Set up autopush from entropy to GitHub (#656) (MB)
