<!-- Name: Report1_0_33 -->
<!-- Version: 3 -->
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
  * Write rebuttal for referee 2 (convergence analysis critic) (MB)
   * Met.
  * Write rebuttals for referees 3 and 4 (MB)
   * Met.
  * Circulate updated version (MB)
   * Met.
 
1. NHNN
 * Do a run with the new smoothed TCD velocity interpretations (DG, SMS)
  * Not met.
 * Obtain new angiograms and TCD data (DG)
  * Not met.
 * Refine automated TCD velocity and cardiac cycle extractor. (DG)
  * Not met.
 * FREEZE: Literature review, analyse gaps in the state-of-the-art (DG)

1. MDT
 * Validate forcing implementation with Poiseuille flow (SMS)
  * Partially Met.
 * Add XML configuration of forcing (SMS, MB)
  * Not met.
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 

1. FSG
 * FREEZE: Plan to finish paper (MB)

1. EXA
 * Create large scale geometries for WP3 (bifurcation) (SMS)
  * Met.
 * Run the 170M lattice site geometry (SMS)
  * Partially met (parametrisation to be discussed).
 * Install PPSTee version of HemeLB on ARCHER (DG)
  * Partially met.
 * Evaluate whether ZOLTAN fixes decomposition problem at 49K cores (DG)
  * Not met.
 * FREEZE: Check sense in doing two-level decomposition (DG)
 * FREEZE: Implement base code for two-level decomposition (DG)
 * FREEZE: Write unit tests for two-level decomposition (DG)

=Other=
 * FREEZE: HemeLB journal club (ALL)
 * Set up push from Miguel's laptop to GitHub (MB)
  * Not met.
 * Run nano production runs (DG)
  * Met.
 * Analyze nano production data (DG)
  * Met.
 * Give talk at King's (MB)
  * Met.
 * Attend ANA-HPC (MB, DG, SMS)
  * Met.
 * Prepare 2014 publication plan (All)
  * Not met.

=Days Out=
 * Visit Ozzy, 1 Day (MB)
 * Easter (All)
 * 4 days off (SMS)

=Cooler=
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Push next release to GitHub. (RN)
 * PAUSED: Work on cardiac electrophysiology project - analyse new data (MB)
 * PAUSED: software paper project
 * PAUSED: Optimisation project
 * PAUSED: Remove hemelb-dev top repository. First check things that can break: fabric, finding binary in regression test, Jenkins. (MB, RN, SMS)
 * PAUSED: Obtain numerical velocity TCD data (DG)
 * PAUSED: Configure Pascal for CI (MB)
 * PAUSED: Configure Jenkins to use new CI machine (MB)
 * PAUSED: (until entropy's hg version is updated): Set up autopush from entropy to GitHub (#656) (MB)
