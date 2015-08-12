<!-- Name: Goals1_0_35 -->
<!-- Version: 3 -->
<!-- Author: schmie -->
# Legend
* FSG: Vascular remodelling (FSG) (MB, TK)
* MDT paper
* NHNN: NHNN clinical validation (DG)
* RBF: Retinal blood flow project with ophthalmologists
* C2: CER2EBRAL - PAUSED
* LRI: Collaboration
* EXA: CRESTA related stuff.

1. RBF
 * Meet Maria Zuluaga (MB)
 * Test the code they developed with the dataset in NifTK (MB)

1. LRI 
 * Work paper revision:
  * Implement feedback from co-authors (MB).
  * Submit revision (MB).
 
1. NHNN
 * FREEZE: Do a run with the new smoothed TCD velocity interpretations (DG, SMS)
 * Obtain new angiograms and TCD data (DG)
 * FREEZE: Refine automated TCD velocity and cardiac cycle extractor. (DG)
 * FREEZE: Literature review, analyse gaps in the state-of-the-art (DG)
 * Prepare project for Mohammed Itani (DG)

1. MDT
 * FREEZE: Validate forcing implementation with Poiseuille flow (SMS)
 * FREEZE: Add XML configuration of forcing (SMS, MB)
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 

1. FSG
 * Plan to finish paper with Ozzy (MB)
 * Host Ozzy (MB)
 * Work with Katie on coupling Chaste to her code (MB)

1. EXA
 * Run the 170M lattice site geometry (SMS)
   * Partially met. (Testing boundary conditions/stability)
 * Analyse previous run (SMS).
   * Partially met. (See above).
 * Scientific analysis of 170M CoW runs (SMS)
 * 49152 core bug hunt for Allinea use case (DG,DSM)
 * FREEZE: Install PPSTee version of HemeLB on ARCHER (DG)
 * FREEZE: Evaluate whether ZOLTAN fixes decomposition problem at 49K cores (DG)
 * FREEZE: Check sense in doing two-level decomposition (DG)
 * FREEZE: Implement base code for two-level decomposition (DG)
 * FREEZE: Write unit tests for two-level decomposition (DG)

=Other=
 * FREEZE: HemeLB journal club (ALL)
 * Set up push from Miguel's laptop to GitHub (MB)
 * Finish nano materials manuscript (DG).
 * Prepare 2014 publication plan (All)

=Days Out=
 * Talk in Manchester (DG)
 * 2 days PRACE meeting BCN (DG)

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