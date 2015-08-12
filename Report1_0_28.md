<!-- Name: Report1_0_28 -->
<!-- Version: 2 -->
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
  * Reconstruct new models.
   * Met.
  * Run new simulations
   * Partially met.
  * FREEZE: 1D-3D justification.
  * FREEZE: Convergence analysis.
 
1. HRS
 * Prepare meeting with doctors (DG)
  * Not met.
 * Run a simulation with average flow profiles (DG)
  * Not met.
 * FREEZE: Obtain numerical velocity TCD data (DG)
 * FREEZE: Contact CABI (DG)

1. MDT
 * Ask Rupert about: particle leaks at boundaries and state of biocolloids code (SMS)
  * Not met.
 * Finish adding forcing to the code (SMS)
  * Partially met.
 * Benchmark forcing implementation with Poiseuille flow (SMS)
  * Blocked on previous.
 * Pending: Implement more complex force fields
 * Pending: Benchmark with e.g. sedimentation in a pipe 

1. C2
 * FREEZE: Get SILK and PED stent designs (DG)
 * Get NifTK running (DG)
  * Met
 * Chase Seb's PA (MB)
  * Met

1. FSG
 * Prepare talk for CRUK (MB)
  * Met
 * Write abstract for WCB'14 (MB)
  * Met

1. EXA
 * Choose a simulation domain: Figueroa or fall back plan (SMS, all)
  * Met. Figueroa agreed waiting to get geometry from him.
 * Preprocessing of simulation domain (discretising surface mesh, maybe segmenting angiograms) (SMS)
  * Blocked on previous.
 * Finish porting HemeLB to ARCHER (DG)
  * Partially met. CTemplate hack to be addressed.

=Other=
 * OK full history release policy (MB, PVC)
  * Not met.
 * Setup new github account (MB)
  * Partially met. 
 * DESCOPE: Configure Pascal for CI (MB)
 * DESCOPE: Configure Jenkins to use new CI machine (MB)
 * Nanomaterials:
  * Pursue nano goals in other sprint (DG)
   * Partially met.

=Days Out=
 * 2020 pre-EAB meeting (DG, MB)
  * Met
 * 1 day holiday (DG)
  * Met. 
 * 1 workshop day (DG)
  * Met. 

=Cooler=
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Prepare 2014 publication plan.
 * PAUSED: Push next release to GitHub. (RN)
 * PAUSED: Work on cardiac electrophysiology project - analyse new data (MB)
 * PAUSED: software paper project
 * PAUSED: Optimisation project
 * PAUSED: Remove hemelb-dev top repository. First check things that can break: fabric, finding binary in regression test, Jenkins. (MB, RN, SMS)
