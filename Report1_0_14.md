<!-- Name: Report1_0_14 -->
<!-- Version: 2 -->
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

1. PVR (RN away, nothing happening here)
 * Finish Virtual site BC implementation & testing
  * Partially met. Works for a single task, bogged down by computer problems.
 * NEW GOAL: make definitions of boundaries, iolets and sites close to these consistent in the code.(RN)
  * Met.
 * BLOCKED: Rerun SBB BFL up to Re=300
 * BLOCKED: Fix GZS/inlet BC (RN)
 * BLOCKED: Run Poiseuille flow simulations up to Re=300 for GZS (RN)
 * BLOCKED: Run with BFL and JY (RN, MB)
 * DESCOPED: If results good, run up to Re=1000 or as high as possible (RN)
 * DESCOPED: Updating manuscript for Poiseuille results (RN, TK)
 * DESCOPED: Rebuttal for above (RN, TK)

1. RSDT setuptool
 * Tidy up code and implement self-consistency check (JN).
  * (to be filled in)
 * Benchmark CGAL implementation against current one (JN).
  * (to be filled in)
 * Get a list and draft an e-mail to start discussion (TK, RN, MB).
  * Met.
 * PAUSED: Research voxel file formats (MD).
 * NEW: Copy wiki from rsdt github repo (JN)
  * Met.
 * NEW: Setup mid project meeting (MB)
  * Met.

1. LRI Methods paper (MB)
 * Define validation methods.
  * Met.
 * Begin validation.
  * Met.

1. Stress Validation - BLOCKED on PV
 * DESCOPED: Compare SBB and BFL for shear stress (MB)
 * DESCOPED: Integrate shear stress analysis code with PV analysis code (MB)

1. FSG
 * Install codes in HECToR, for MAPPER collaboration (MB)
  * Met.
 * Now that MUSCLE is installed, install MTO in HECToR, for MAPPER collaboration (DG)
  * Met. 

1. HRS
 * Start study on vascular accommodation (DG) + Optional: Apply for a UCL small fund grant for this project (DG)
  * Not met.
 * Contact Fergus about angiography scans (DG).
  * Met.

1. Optimisation
 * Debug functions in whole socket (JJ)
  * Met.
 * Think about higher level design (MB, JJ, RN)
  * Met.
 * NEW GOAL: Create unit test comparing SSE vs. non-SSE code. (JJ)
  * Not met.

# Other
 * Finish tutorial content for MAPPER Summer School (DG)
  * Met.
 * Attend MAPPER Summer School (DG)
  * Met.
 * Do tasks for Nanomaterials project (DG)
  * Met.
 * Assess feasibility of running Paraview in client/server mode on CCS hardware (Lev)
  * Partially met.
 * Get JYU connected to PACS server for segmentation data (RN, JJ)
  * Partially met, corresponded with JYU but further tasks required by Lev/Stefan.
 * Assist Jens Doleschal with the CRESTA performance efforts. (JJ)
  * Partially met, reproduction test to be done.
 * DESCOPE: Fix Jenkins
 * Sort out a PPSTee branch for Gregor (RN)
  * Met.
 * Document config.xml format. (MB)
  * Not met.
 * FREEZE: Define a consistent config.xml format, including versioning and a schema, and updating the setuptool to comply.
 * NEW GOAL: Assess CRESTA deliverable workload. (RN)
  * Not met.