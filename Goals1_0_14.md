<!-- Name: Goals1_0_14 -->
<!-- Version: 4 -->
<!-- Author: derek -->
TODO: discuss how we can get CRESTA properly on track.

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
 * BLOCKED: Rerun SBB BFL up to Re=300
 * BLOCKED: Fix GZS/inlet BC (RN)
 * BLOCKED: Run Poiseuille flow simulations up to Re=300 for GZS (RN)
 * BLOCKED: Run with BFL and JY (RN, MB)
 * DESCOPED: If results good, run up to Re=1000 or as high as possible (RN)
 * DESCOPED: Updating manuscript for Poiseuille results (RN, TK)
 * DESCOPED: Rebuttal for above (RN, TK)

1. RSDT setuptool
 * Tidy up code and implement self-consistency check (JN).
 * Benchmark CGAL implementation against current one (JN).
 * Get a list and draft an e-mail to start discussion (TK, RN, MB).
 * PAUSED: Research voxel file formats (MD).
 * NEW: Copy wiki from rsdt github repo (JN)
 * NEW: Setup mid project meeting (MB)

1. LRI Methods paper (MB)
 * Define validation methods
 * Begin validation

1. Stress Validation - BLOCKED on PV
 * DESCOPED: Compare SBB and BFL for shear stress (MB)
 * DESCOPED: Integrate shear stress analysis code with PV analysis code (MB)

1. FSG
 * DESCOPED: Install codes in HECToR, for MAPPER collaboration (MB)
 * Now that MUSCLE is installed, install MTO in HECToR, for MAPPER collaboration (DG)

1. HRS
 * Start study on vascular accomodation (DG) + Optional: Apply for a UCL small fund grant for this project (DG)
 * Contact Fergus about angiography scans (DG).

1. Optimisation
 * Debug functions in whole socket (JJ)
 * Think about higher level design (MB, JJ, RN)

# Other
 * Finish tutorial content for MAPPER Summer School (DG)
 * Attend MAPPER Summer School (DG)
 * Do tasks for Nanomaterials project (DG)
 * Assess feasibility of running Paraview in client/server mode on CCS hardware (Lev)
 * Get JYU connected to PACS server for segmentation data (RN, JJ)
 * Assist Jens Doleschal with the CRESTA performance efforts. (JJ)
 * DESCOPE: Fix Jenkins
 * Sort out a PPSTee branch for Gregor (RN)
 * Document and clean up config.xml format.
