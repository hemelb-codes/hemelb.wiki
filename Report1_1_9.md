<!-- Name: Report1_1_9 -->
<!-- Version: 3 -->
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
* GIG: Grids in grids (setup tool eCSE project)

# Goals
1. GIG
 * Code new setup tool algorithm to iterate over triangles instead of points in Python (RN).
  * Partially met.
 * NEW: Set up plans for the coming 2 months (DG, RN)
  * Met.
 * FREEZE: convert python to C++
 * FREEZE: Write unit tests for this initial implementation. (RN)
 * FREEZE: Test consistency of fluid domains between old and new versions. (RN)
 * FROZEN: Write interface to load partitioned geometries back into Protopart (DG)
1. RBC
 * Review code to date (MB)
  * Not met.
 * FREEZE: Migrate RBCs from core to core (incorporate into coalesced comms framework) (MA)
 * Implement algorithm that figures out communication needs when a cell spans multiple processors (MA)
   * descoped
 * Break particle inlet/outlet task into smaller components and create tickets (GM, MA, MB)
  * Met.
 * NEW: Break particle inlet/outlet task into smaller components and create tickets for parallelisation tasks (GM, MA, MB)
  * Met.
 * Implement *meta*-functional on top of current RBC force/energy computation so we cells can be faded in and out (MA)
  * met.
 * NEW: adding/removing particles from simulation
  * met
 * Update CMake in pauli (and planck if it appears) (SMS)
  * Met. Does not resolve problem.
 * NEW: Move CI to ISD (MA)
    * not met
 * NEW: Send/Receive new SSH keys (MA, All)
    * not met
 * Prepare Q2 report (MB).
  * Partially met.
 * Put together agenda for meeting on May 14-15 (MB, TK)
  * Not met. 
 * Check bug in Timm's sequential code (MA)
  * Not met.
 * FROZEN: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * FROZEN: Write to Timm, if BFL extension is required (MB)
1. RBF
 * Write up EMBC conference paper (MB)
  * Met.
 * FROZEN: E-mail Maria Zuluaga about code not working (DG)
1. LRI 
 * Wait to hear about enquiry letter Nature Methods manuscript and plan forward (MB)
  * Met. The answer is no.
1. NHNN
 * Write tests for new velocity inlet functionality (DG)
  * Not met.
 * Document new velocity inlet functionality (DG)
  * Not met.
 * Run and analyze MCA simulations with better velocity inlets (DG)
  * Not met.
 * FREEZE: Recommission Ohm (DG)
 * FREEZE: E-mail Maria Zuluaga about code not working (DG,MB)

1. MDT
 * Update output framework / Python script (SMS)
  * Partially met.
 * Validate forcing implementation with Poiseuille flow (SMS)
  * Not met. 
 * Design biocolloid output strategy for large number of particles (SMS)
  * Partially met.
 * FREEZE: Add XML configuration of forcing (SMS, MB)
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 
1. FSG
 * Couple GTPase PDEs and CPM (MB)
  * Not met.
 * FROZEN: Finish up paper with Ozzy (MB)
 * Send draft of previous paper to Derek (MB)
  * Met.
1. Other
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Liase with UKCOMES to get a HemeLB repo created at !CCPForge (SMS)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).

# Days Out
 * 3 days away (DG)
 * All but 2 days away (GM) 

# Cooler
 * PAUSED: HemeLB journal club (ALL)
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)
 * PAUSED: Configure Jenkins to use new CI machine (MB)