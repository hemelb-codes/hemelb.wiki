<!-- Name: Report1_0_34 -->
<!-- Version: 1 -->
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
  * Met.
 * Test the code they developed with the dataset in NifTK (MB)
  * Descoped: I'm unable to access the functionality.
 * Report back to them (MB)
  * Met.

1. LRI 
 * Work paper revision:
  * Get feedback from co-authors.
   * Met.
 
1. NHNN
 * Do a run with the new smoothed TCD velocity interpretations (DG, SMS)
  * Not met.
 * Obtain new angiograms and TCD data (DG)
  * Not met.
 * Refine automated TCD velocity and cardiac cycle extractor. (DG)
  * Not met.
 * Write proposal for ethics (DG).
  * Met.
 * FREEZE: Literature review, analyse gaps in the state-of-the-art (DG)

1. MDT
 * Validate forcing implementation with Poiseuille flow (SMS)
 * Add XML configuration of forcing (SMS, MB)
  * Not met.
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 

1. FSG
 * FREEZE: Plan to finish paper (MB)

1. EXA
 * Run the 170M lattice site geometry (SMS)
 * Analise previous run (SMS).
 * Install PPSTee version of HemeLB on ARCHER (DG)
  * Not met.
 * Do new runs for Allinea collaboration (DG).
  * Met.
 * FREEZE: Evaluate whether ZOLTAN fixes decomposition problem at 49K cores (DG)
 * FREEZE: Check sense in doing two-level decomposition (DG)
 * FREEZE: Implement base code for two-level decomposition (DG)
 * FREEZE: Write unit tests for two-level decomposition (DG)

=Other=
 * FREEZE: HemeLB journal club (ALL)
 * Set up push from Miguel's laptop to GitHub (MB)
  * Not met.
 * Work on nano materials manuscript (DG).
  * Met.
 * Fix multiscale unit test (DG).
  * Met.
 * Prepare 2014 publication plan (All)
  * Not met.

=Days Out=
 * May day bank holiday
 * 1 day meeting UvA (DG)
 * 1 day away CRESTA (DG, SMS)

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
