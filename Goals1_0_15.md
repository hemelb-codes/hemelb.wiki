<!-- Name: Goals1_0_15 -->
<!-- Version: 3 -->
<!-- Author: derek -->
# Legend
* PVR: Physics validation revision (RN,MB,TK) - aim for submission by mid July.
* NBC: Nash Boundary Condition paper ().
 * Paused.
* LRI: LRI Methods paper (MB)
* FSG: Vascular remodelling (FSG) (MB, TK)
 * Focus on validation of HemeLB shear stress estimates. Short communication.
 * MAPPER collaboration
* HRS: Heart rate sampling (DG)
* PLB: HemeLB-Palabos coupling (DG)
* LBC : HemeLB-Chaste couplinig (MB, DG)

1. PVR 
 * Recomission Hywel's machine (RN)
 * Rerun SBB BFL up to Re=100 (RN)
 * Fix GZS/inlet BC and run Poiseuille flow simulations up to Re=100 for GZS (RN)
 * Updating manuscript for Poiseuille results (RN, TK)
 * Rebuttal for above (RN, TK)
 * Modify velocity inlet for Womersley flow (MB)
 * Optional: Run with BFL and JY (RN, MB)
 * FROZEN: Finish Virtual site BC implementation & testing

1. RSDT setuptool
 * Tidy up code and implement self-consistency check (JN).
 * Benchmark CGAL implementation against current one (JN).
 * Send e-mails out to the LB community (e.g. UKCOMES) (MB).
 * PAUSED: Research voxel file formats (MD).
 * Confirm mid project meeting (RSDT)

1. LRI Methods paper 
 * Finish validation including writeup. (MB)
 * E-mail CRUK to write their part of the paper. (MB)

1. Stress Validation - BLOCKED on PV
 * DESCOPED: Compare SBB and BFL for shear stress (MB)
 * DESCOPED: Integrate shear stress analysis code with PV analysis code (MB)

1. FSG
 * Install MUSCLE in Oxford server. (DG)
 * Optional: Start to port the HemeLB-CHASTE script to MUSCLE. (DG)

1. HRS
 * FREEZE: Start study on vascular accommodation (DG)
 * Organize Meeting with Fergus on next steps (DG).

1. Optimisation
 * Commit the final code to repo. (JJ)
 * Write up summary for this project (JJ) 
 * Try to get the code working on HECToR (possibly with AVX) (JJ)
 * Create unit test comparing SSE vs. non-SSE code. (JJ)

# Other
 * Provide Fang and Gregor with performance data. (JJ, DG)
 * Compile PPSTee on HECToR and measure performance. (JJ)
 * Work on CRESTA quarterly report. (JJ)
 * Write a research plan for AUB student (DG, JJ) - don't forget about copyright issues!
 * Modify and submit Coalesced Communication paper (RN, DG)
 * Finish CLMS poster (DG)
 * Prepare talk for Biennial conference in Glasgow (DG)
 * Attend Biennial conference in Glasgow + CLMS Symposium (DG)
 * Work with James in Oxford (1 day) (MB)
 * Transfer PACS data to Qatar. (MB)
 * Assess CRESTA deliverable workload. (RN)
 * Get JYU connected to PACS server for segmentation data (RN)
 * Assess feasibility of running Paraview in client/server mode on CCS hardware (Lev)
 * FREEZE: Assist Jens Doleschal with the CRESTA performance efforts. (JJ)
 * DESCOPE: Fix Jenkins
 * FREEZE: Document config.xml format. (MB)
 * FREEZE: Define a consistent config.xml format, including versioning and a schema, and updating the setuptool to comply.

