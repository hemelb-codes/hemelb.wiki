<!-- Name: Report1_1_0 -->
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
* RBC: ARCHER project, adding deformable particles

# Goals
1. RBC
 * Implement membrane mechanical model in isolation (MA)
  * Partially met: bending energies computed for facets pairwise, some geometry infrastructure. Missing a number of other interactions.
 * Figure out ARCHER users and time allocation (MB)
  * Not met.
 * Give MA access to Jenkis server (MB)
  * Not met.
1. RBF
 * FREEZE: E-mail Maria Zuluaga about code not working (MB)
1. LRI 
 * Send Derek Steph's report (MB)
  * Not met.
 * Run new simulations for LRI people (MB)
  * Partially met: half of them done.
 * Finish script to find results at particular points in space (MB)
  * Met.
1. NHNN
 * FREEZE: Recommission Ohm (DG)
 * Work on  velocity inlets (DG)
  * Not met.
1. MDT
 * FREEZE: Push Guo forcing branch (SMS)
 * FREEZE: Validate forcing implementation with Poiseuille flow (SMS)
 * FREEZE: Add XML configuration of forcing (SMS, MB)
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 
1. FSG
 * Plan to finish paper with Ozzy (MB)
  * Not met. Not meeting Ozzy until next sprint.
 * Work with Katie on coupling Chaste to her code (MB)
  * Met.
1. EXA
 * Interface protopar with PPSTee (DG)
  * Partially met: PPSTee and ProtoPart working locally but not coupled.
 * FREEZE: Install HemeLB-PPSTee and look at Zoltan settings there (DG)
1. Other
 * Set up autopush from entropy to GitHub  (#656) (MB)
  * Not met.
 * FREEZE: Liase with UKCOMES to get a HemeLB repo created at !CCPForge (SMS)
 * FREEZE: Push next release to !CCPForge (MB)
 * List CI related maintenance tasks (all).
  * Not met.

# Days Out
 * Paper hackathon 10-12 September (DG, MB, MA)
  * Met.

# Cooler
 * PAUSED: HemeLB journal club (ALL)
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)
 * PAUSED: Configure Jenkins to use new CI machine (MB)
