<!-- Name: Report1_0_35 -->
<!-- Version: 1 -->
<!-- Author: derek -->
# Legend
* FSG: Vascular remodelling (FSG) (MB, TK)
* MDT paper
* NHNN: NHNN clinical validation (DG)
* RBF: Retinal blood flow project with ophthalmologists
* C2: CER2EBRAL - PAUSED
* LRI: Collaboration
* EXA: CRESTA related stuff.
* COW: Circle of Willis project (MI)

1. RBF
 * Meet Maria Zuluaga (MB)
  * ?
 * Test the code they developed with the dataset in NifTK (MB)
  * ?

1. LRI 
 * Work paper revision:
  * Implement feedback from co-authors (MB).
   * Met?
  * Submit revision (MB).
   * Met? 

1. NHNN
 * FREEZE: Do a run with the new smoothed TCD velocity interpretations (DG, SMS)
 * Obtain new angiograms and TCD data (DG)
  * Partially met. Received the TCD data.
 * FREEZE: Refine automated TCD velocity and cardiac cycle extractor. (DG)
 * FREEZE: Literature review, analyse gaps in the state-of-the-art (DG)
 * Prepare project for Mohammed Itani (DG)
  * Met

1. MDT
 * Test forcing implementation with Poiseuille flow in a cylinder, comparing against analytical results (SMS)
  * UNFROZEN, as a result of last week's meetings.
 * Create rudimentary forcing regression test, based on the cylinder. (SMS)
  * UNFROZEN, as a result of last week's meetings.
 * FREEZE: Add XML configuration of forcing (SMS, MB)
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 

1. FSG
 * Plan to finish paper with Ozzy (MB)
  * ?
 * Host Ozzy (MB)
  * ?
 * Work with Katie on coupling Chaste to her code (MB)
  * ?

1. EXA
 * 49152 core bug hunt for Allinea use case (DG,SMS)
  * Met.
 * FREEZE: Install PPSTee version of HemeLB on ARCHER (DG)
 * FREEZE: Evaluate whether ZOLTAN fixes decomposition problem at 49K cores (DG)
 * FREEZE: Check sense in doing two-level decomposition (DG)
 * FREEZE: Implement base code for two-level decomposition (DG)
 * FREEZE: Write unit tests for two-level decomposition (DG)

1. COW
 * Run the 170M lattice site geometry (SMS)
  * Met. 
 * Analyse previous run (SMS).
  * Met.
 * Scientific analysis of 170M CoW runs (SMS)
  * Descoped for now. Becomes part of MI's project.
 * Install PyNS
  * Met.
 * Install HemeLB
  * Not met.
 * Read up on the literature (multiscale)
  * Partially met.
 * Read up on the literature (Circle of Willis)
  * In progress.

=Other=
 * FREEZE: HemeLB journal club (ALL)
 * Set up push from Miguel's laptop to GitHub (MB)
  * ?
 * Finish nano materials manuscript (DG).
  * Partially met.
 * Prepare 2014 publication plan (All)
  * Partially met. This needs writing up.

=Days Out=
 * Talk in Manchester (DG)
 * 2 days PRACE meeting BCN (DG)

=Cooler=
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Push next release to GitHub. (RN)
 * PAUSED: Work on cardiac electrophysiology project - analyse new data (MB)
 * PAUSED: Remove hemelb-dev top repository. First check things that can break: fabric, finding binary in regression test, Jenkins. (MB, RN, SMS)
 * PAUSED: Configure Pascal for CI (MB)
 * PAUSED: Configure Jenkins to use new CI machine (MB)
 * PAUSED: (until entropy's hg version is updated): Set up autopush from entropy to GitHub (#656) (MB)