<!-- Name: Goals1_0_30 -->
<!-- Version: 4 -->
<!-- Author: miguel -->
# Legend
* FSG: Vascular remodelling (FSG) (MB, TK)
 * Focus on validation of HemeLB shear stress estimates. Short communication.
* MDT paper
* NHNN: NHNN clinical validation (DG)
* RBF: Retinal blood flow project with ophthalmologists
* C2: CER2EBRAL
* LRI: Collaboration
* EXA: CRESTA related stuff.

1. RBF
 * Look into segmentation of AV-crossing scan (MB).

1. LRI 
 * Work paper revision:
  * 1D-3D justification (MB).
   * Meet Becky@UCLBioMechanics and decide whether we can include 1D-3D comparisons (MB)
  * Finish rebuttal referee 1 (MB)
  * Design convergence analysis (MB).
  * Run convergence analysis (MB)
  * FREEZE: Write rebuttal for referee 2 (convergence analysis critic) (MB)
  * FREEZE: Write rebuttals for referees 3 and 4 (MB)
 
1. NHNN
 * Inquire about new angiograms and velocity measurements (DG)
 * Literature review, analyse gaps in the state-of-the-art (DG)
 * Plan a publication (DG)
 * FREEZE: Obtain numerical velocity TCD data (DG)

1. MDT
 * ? (to be filled in by Sebastian)
 * Finish adding forcing to the code (SMS)
 * Benchmark forcing implementation with Poiseuille flow (SMS)
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 

1. C2 
 * FREEZE: Get SILK and PED stent designs (DG)

1. FSG
 * Prepare proof of concept simulation for Katie@Harvard (former CRUK) (MB)

1. EXA
 * Preprocessing of simulation domain (discretising surface mesh, maybe segmenting angiograms) (SMS)
 * Have a think about inlet/outlet boundary conditions (all)
 * Run a simulation  and analyze performance (SMS)
 * BLOCKED: Write a report about all this (SMS,DG)
 * Address CTemplate hack. (DG)

=Other=
 * Read relevant literature as part of the HemeLB journal club (ALL)
 * DESCOPE: Configure Pascal for CI (MB)
 * DESCOPE: Configure Jenkins to use new CI machine (MB)
 * Nanomaterials:
  * Pursue nano goals in other sprint (DG)
 * Reviews MMS2014 workshop paper and arrange other reviews. (DG)
 * Set up autopush from entropy to GitHub (#656) (MB)

=Days Out=
 * RSDT interview day (MB)
 * 2 Software Carpentry Days (MB,DG)

=Cooler=
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Prepare 2014 publication plan.
 * PAUSED: Push next release to GitHub. (RN)
 * PAUSED: Work on cardiac electrophysiology project - analyse new data (MB)
 * PAUSED: software paper project
 * PAUSED: Optimisation project
 * PAUSED: Remove hemelb-dev top repository. First check things that can break: fabric, finding binary in regression test, Jenkins. (MB, RN, SMS)
