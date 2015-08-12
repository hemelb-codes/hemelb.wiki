<!-- Name: Report1_0_29 -->
<!-- Version: 3 -->
<!-- Author: miguel -->
# Legend
* FSG: Vascular remodelling (FSG) (MB, TK)
 * Focus on validation of HemeLB shear stress estimates. Short communication.
* MDT paper
* HRS: Heart rate sampling and clinical validation (DG)
* RBF: Retinal blood flow project with ophthalmologists
* C2: CER2EBRAL
* LRI: Collaboration
* EXA: CRESTA related stuff.

1. RBF
 * Look into segmentation of AV-crossing scan (MB).
  * Not met.

1. LRI 
 * Work paper revision:
  * Run new simulations (MB)
   * Met
  * 1D-3D justification (MB).
   * Send Becky@UCLBioMechanics network definition for her to run 1D (MB)
    * Met
  * NEW: Write rebuttal referee 1 (MB)
   * Partially met.
  * FREEZE: Convergence analysis (MB).
 
1. HRS
 * Prepare meeting with doctors (DG)
  * Met.
 * Run a simulation with average flow profiles (DG)
  * Met.
 * FREEZE: Obtain numerical velocity TCD data (DG)
 * FREEZE: Contact CABI (DG)

1. MDT
 * Ask Rupert about: particle leaks at boundaries and state of biocolloids code (SMS)
  * Met.
 * Finish adding forcing to the code (SMS)
  * In progress, still debugging (several function call bugs squashed). Possible issues with viz or data analysis.
 * Benchmark forcing implementation with Poiseuille flow (SMS)
  * Blocked by above.
 * Pending: Implement more complex force fields
 * Pending: Benchmark with e.g. sedimentation in a pipe 

1. C2 
 * FREEZE: Get SILK and PED stent designs (DG)

1. FSG
 * Document and commit cellular Potts code to main Chaste repo (MB)
  * Met.

1. EXA
 * Get agreed geometry from Figueroa (SMS, all)
  * Met.
 * Preprocessing of simulation domain (discretising surface mesh, maybe segmenting angiograms) (SMS)
  * Partially met.
 * Address CTemplate hack. (DG)
  * Not met.
 * FREEZE: Have a think about inlet/outlet boundary conditions (all)

=Other=
 * Read relevant literature as part of the HemeLB journal club (ALL)
  * Not met. Needs rescheduling due to illness, etc. 
 * OK full history release policy (MB, PVC)
  * Not met.
 * Setup new github account (MB)
  * Met.
 * Teach MATLAB course at CoMPLEX, 4 mornings (MB)
  * Met.
 * DESCOPE: Configure Pascal for CI (MB)
 * DESCOPE: Configure Jenkins to use new CI machine (MB)
 * Nanomaterials:
  * Pursue nano goals in other sprint (DG)
   * Met.
 * Begin reviews on MMS2014 workshop papers. (DG)
  * Met.

=Days Out=
 * 1 day holiday (DG).
 * 1 day meeting in Amsterdam (DG)
 * 2 days of LB3D (SMS)

=Cooler=
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Prepare 2014 publication plan.
 * PAUSED: Push next release to GitHub. (RN)
 * PAUSED: Work on cardiac electrophysiology project - analyse new data (MB)
 * PAUSED: software paper project
 * PAUSED: Optimisation project
 * PAUSED: Remove hemelb-dev top repository. First check things that can break: fabric, finding binary in regression test, Jenkins. (MB, RN, SMS)
