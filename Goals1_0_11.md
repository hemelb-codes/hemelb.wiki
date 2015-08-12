<!-- Name: Goals1_0_11 -->
<!-- Version: 7 -->
<!-- Author: miguel -->
# Legend
* PVR: Physics validation revision (RN,MB,TK).
* NBC: Nash Boundary Condition paper ().
 * Paused. Targeting ICMMES 2012 in May?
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
 * BLOCKED: Fix GZS/inlet BC (RN)
 * BLOCKED: Run Poiseuille flow simulations up to Re=100 for GZS (RN)
 * BLOCKED: Run with BFL and JY (RN, MB)
 * BLOCKED: If results good, run up to Re=1000 or as high as possible (RN)
 * BLOCKED: Updating manuscript for Poiseuille results (RN, TK)
 * DESCOPED: Rebuttal for above (RN, TK)

1. PLB
 * Merge multiscale branch into default (DG)

1. LRI
 * Methods paper (MB)
  * Write introduction and literature review.

1. FSG
 * DESCOPED: Compare SBB and BFL for shear stress(MB)
 * DESCOPED: Integrate shear stress analysis code with PV analysis code (MB)
 * Install codes in HECToR, for MAPPER collaboration (MB)
 * Arrange MUSCLE installation in HECToR, for MAPPER collaboration (DG)

1. HRS
 * Prepare for NHNN meeting, involves reading review article (DG)

1. Optimisation
 * Determine CPU vs memory bound (JJ)
 * FLOPS and FLOPS to memory access profiling (JJ)
 * Go through the results at the end of the sprint (ALL)

1. RSDT setuptool
 * Port code to Mountain Lion (with CMake tests ideally) (JN)
 * Find a broken STL/parameter combination for a vessel network, required for benchmarking (MB)
 * Voxelise something simple with CGAL, start with the provided cylinder (JN).
 * Research voxel file formats (MD)
 * BLOCKED: Benchmark CGAL implementation against current one.
 * Send RSDT Rupert's proposed improvements (MB, RN).

Other:
 * Follow up on JYU segmentation paper (JJ)
 * Telco with Qataris to adjourn project start (MB, DG, PVC)
 * Take 2 days off (DG) - returning on the 7th.
 * Review a JoCS paper (DG)
 * NEW: write CoMPLEX project proposals (one with LRI people and another with cardiac people). Deadline 29 April.
 * NEW: allow Qataris to connect to the CCS PACS server
