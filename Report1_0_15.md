<!-- Name: Report1_0_15 -->
<!-- Version: 5 -->
<!-- Author: miguel -->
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
  * Met 
 * Rerun SBB BFL up to Re=100 (RN)
  * Met. Up to Re=300.
 * Fix GZS/inlet BC (RN)
  * Met
 * Run Poiseuille flow simulations up to Re=100 for GZS (RN)
  * Partially met. Up to Re=300.
 * Updating manuscript for Poiseuille results (RN, TK)
  * Some progress
 * Rebuttal for above (RN, TK)
  * Not met
 * Modify velocity inlet for Womersley flow (MB)
  * Met.
 * Optional: Fix and run with BFL and JY (RN, MB)
  * Met. JY won't be considered due to poor performance (only Re=1).
 * FROZEN: Finish Virtual site BC implementation & testing

1. RSDT setuptool
 * Tidy up code and implement self-consistency check (JN).
  * Progress.
 * BLOCKED: Benchmark CGAL implementation against current one (JN).
 * Send e-mails out to the LB community (e.g. UKCOMES) (MB).
  * Not met. Announce at UKCOMES (Timm's talk, 2 July).
 * PAUSED: Research voxel file formats (MD).
 * Confirm mid project meeting (RSDT)
  * Not met.

1. LRI Methods paper 
 * Finish validation including writeup. (MB)
  * Met.
 * E-mail CRUK to write their part of the paper. (MB)
  * Not met.

1. Stress Validation - BLOCKED on PV
 * DESCOPED: Compare SBB and BFL for shear stress (MB)
 * DESCOPED: Integrate shear stress analysis code with PV analysis code (MB)

1. FSG
 * Install MUSCLE in Oxford server. (DG)
  * Met (though detailed testing has yet to commence on both HECToR and Roley).
 * Optional: Start to port the HemeLB-CHASTE script to MUSCLE. (DG)
  * Not met (yet).

1. HRS
 * FREEZE: Start study on vascular accommodation (DG)
 * Organize Meeting with Fergus on next steps (DG).
  * Not met.

1. Optimisation
 * Commit the final code to repo. (JJ)
  * Met.
 * Write up summary for this project (JJ) 
  * Not met.
 * Try to get the code working on HECToR (possibly with AVX) (JJ)
  * Not met.
 * Create unit test comparing SSE vs. non-SSE code. (JJ)
  * Met (by updating current unit tests)

# Other
 * Provide Fang and Gregor with performance data. (JJ, DG)
  * Not met
 * Compile PPSTee on HECToR and measure performance. (JJ)
  * In progress.
 * Work on CRESTA quarterly report. (JJ)
  * Not met
 * Write a research plan for AUB student (DG, JJ) - don't forget about copyright issues!
  * Met.
 * Modify and submit Coalesced Communication paper (RN, DG)
  * Met.
 * Finish CLMS poster (DG)
  * Met.
 * Prepare talk for Biennial conference in Glasgow (DG)
  * Met. 
 * Attend Biennial conference in Glasgow + CLMS Symposium (DG)
  * Met.
 * Work with James in Oxford (1 day) (MB)
  * Met.
 * Transfer PACS data to Qatar. (MB)
  * Network issues not solved yet.
 * Assess CRESTA deliverable workload. (RN)
  * Nothing for WP6 and some for WP5. Contributions to be written by early September 
 * Get JYU connected to PACS server for segmentation data (RN)
  * Blocked on Lev.
 * Assess feasibility of running Paraview in client/server mode on CCS hardware (Lev)
  * Met. Pascal suggested. Over to Lev now.
 * Write CLMS talk (MB)
  * Met.
 * Support PPStee EASC paper (RN)
  * Not met.
 * FREEZE: Assist Jens Doleschal with the CRESTA performance efforts. (JJ)
 * DESCOPE: Fix Jenkins
 * FREEZE: Document config.xml format. (MB)
 * FREEZE: Define a consistent config.xml format, including versioning and a schema, and updating the setuptool to comply.
