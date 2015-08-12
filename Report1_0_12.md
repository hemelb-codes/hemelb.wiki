<!-- Name: Report1_0_12 -->
<!-- Version: 1 -->
<!-- Author: derek -->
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
 * Finish Virtual site BC implementation & testing
  * Progress.
 * Rerun SBB BFL up to Re=300
  * Not met.
 * BLOCKED: Fix GZS/inlet BC (RN)
 * BLOCKED: Run Poiseuille flow simulations up to Re=300 for GZS (RN)
 * BLOCKED: Run with BFL and JY (RN, MB)
 * DESCOPED: If results good, run up to Re=1000 or as high as possible (RN)
 * DESCOPED: Updating manuscript for Poiseuille results (RN, TK)
 * DESCOPED: Rebuttal for above (RN, TK)

1. PLB
 * Locate and define the exact data fields to be collected and exchanged by the multiscale code (DG)
  * Not met, due to extra workload on nanomaterials. 
 * Review the design of the multiscale implementation and assess whether changes are needed to accomodate this new scenario. (DG)
  * Not met, due to extra workload on nanomaterials.

1. LRI Methods paper (MB)
 * Finish literature review.
  * Met
 * Define validation methods
  * Not met
 * Begin validation
  * Not met

1. Stress Validation - BLOCKED on PV
 * DESCOPED: Compare SBB and BFL for shear stress (MB)
 * DESCOPED: Integrate shear stress analysis code with PV analysis code (MB)

1. FSG
 * DESCOPED: Install codes in HECToR, for MAPPER collaboration (MB)
 * Install MUSCLE in HECToR, for MAPPER collaboration (DG)
  * Partially met. MUSCLE has been installed, but the Boost dependency of the MUSCLE Transport Overlay is still giving issues.

1. HRS
 * Decide whether it makes sense to apply for a UCL small fund grant for this project (DG)
  * Partially met. I now found out that I am able to apply, but I am not sure whether I can think of a solid concrete project.
 * NEW: define research plan for Complex summer project (or us if we don't get a complexer)
  * Met. Will try to circulate this asap.

1. Optimisation
 * Measure single socket performance.
  * Not met due to bug. Bug has been fixed.
 * Rewrite functions (CalculateDensityAndMomentum, CalculatedFEq) to enable loop unrolling/vectorising.
  * First one rewritten (10% overall improvement).

1. RSDT setuptool
 * Voxelise something simple with CGAL, start with the provided cylinder (JN).
  * ongoing
 * BLOCKED: Benchmark CGAL implementation against current one.
 * PAUSED: Research voxel file formats (MD).

Other:
 * Get JYU connected to PACS server for segmentation data (RN, JJ)
  * No progress
 * Assist Jens Doleschal with the CRESTA performance efforts. (JJ)
  * Met.
 * Fix regression tests (both on HECToR and henry@ucl, fermi@ucl) (DG, MB, JJ)
  * Met.
 * DESCOPED: Fix Jenkins
 * Finish new version of MPWide software paper (DG)
  * Met
 * Finish review for JoCS (DG)
  * Met
 * NEW: Sort out a PPSTee branch for Gregor (RN)
  * Not met
