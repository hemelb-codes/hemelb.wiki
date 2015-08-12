<!-- Name: Report1_0_11 -->
<!-- Version: 5 -->
<!-- Author: rupert -->
# Legend
* PVR: Physics validation revision (RN,MB,TK).
* NBC: Nash Boundary Condition paper ().
 * Paused.
* LRI: LRI Methods paper (MB)
* FSG: Vascular remodelling (FSG) (MB, TK)
 * Focus on validation of HemeLB shear stress estimates. Short communication.
 * MAPPER collaboration
* HRS: Heart rate sampling (DG)
* PLB: HemeLB-Palabos coupling (DG)
* LBC : HemeLB-Chaste couplinig (MB, DG)

# Goals

1. PVR
 * Look into pressure outlet errors (RN)
  * Met.
 * NEW GOAL: *fix* pressure outlet errors (RN)
  * Partially met.
 * BLOCKED: Fix GZS/inlet BC (RN)
 * BLOCKED: Run Poiseuille flow simulations up to Re=100 for GZS (RN)
 * BLOCKED: Run with BFL and JY (RN, MB)
 * DESCOPED: If results good, run up to Re=1000 or as high as possible (RN)
 * DESCOPED: Updating manuscript for Poiseuille results (RN, TK)
 * DESCOPED: Rebuttal for above (RN, TK)

1. PLB
 * Merge multiscale branch into default (DG)
  * Met.

1. LRI
 * Methods paper (MB)
  * Write introduction and literature review.
   * Intro met, lit rev partially met.
  * NEW GOAL: Figure out what to do with the diameters in the network (MB)
   * Met: LRI guys to do corrosion casts of networks

1. FSG
 * DESCOPED: Compare SBB and BFL for shear stress (MB)
 * DESCOPED: Integrate shear stress analysis code with PV analysis code (MB)
 * DESCOPED: Install codes in HECToR, for MAPPER collaboration (MB)
 * DESCOPED: Arrange MUSCLE installation in HECToR, for MAPPER collaboration (DG)

1. HRS
 * Prepare for NHNN meeting, involves reading review article (DG)
  * Met.

1. Optimisation
 * Determine CPU vs memory bound (JJ)
  * Met
 * FLOPS and FLOPS to memory access profiling (JJ)
  * Met
 * Go through the results at the end of the sprint (ALL)
  * Not met
 * NEW GOAL: Assess code performance using Intel VTune (JJ)
  * Partially met

1. RSDT setuptool
 * Port code to Mountain Lion (with CMake tests ideally) (JN)
  * Met.
 * Find a broken STL/parameter combination for a vessel network, required for benchmarking (MB)
  * Met
 * Voxelise something simple with CGAL, start with the provided cylinder (JN).
  * Not met - but good progress
 * Research voxel file formats (MD).
  * Progress.
 * BLOCKED: Benchmark CGAL implementation against current one.
 * Send RSDT Rupert's proposed improvements (MB, RN).
  * Doubly met.

Other:
 * Follow up on JYU segmentation paper (JJ, +RN)
  * Rupert sent a brief intro, awaits fix on PACS server and input from Jussi.
 * Telco with Qataris to adjourn project start (MB, DG, PVC)
  * Met - segmentation part to start now, rest delayed until autumn
 * Take 2 days off (DG) - returning on the 7th.
  * Met
 * Review a JoCS paper (DG)
  * Not Met
 * NEW: write CoMPLEX project proposals (one with LRI people and another with cardiac people). Deadline 29 April.
  * Met.
 * NEW: allow Qataris to connect to the CCS PACS server (MB)
  * Met
 * NEW GOAL: Assist Jens Doleschal with the CRESTA performance efforts. (JJ)
  * Met, but ongoing.
