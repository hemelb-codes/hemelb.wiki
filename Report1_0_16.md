<!-- Name: Report1_0_16 -->
<!-- Version: 5 -->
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
 * Filling missing Poiseuille simulations (RN).
  * Met
 * Get setup for the Womersley runs (geometries, parameters, new inlets, etc.) (RN).
  * Met
 * Run Womersley flow simulations (RN)
  * Met
 * Updating manuscript for Poiseuille results (RN, TK)
  * Partially met
 * Updating manuscript for Womersley results (RN, TK)
  * Not met
 * Rebuttal (RN, TK)
  * Timm's bit partially met / RN: not met
 * FROZEN: Finish Virtual site BC implementation & testing.
 * FROZEN: Torus simulations will be considered in future work.

1. RSDT setuptool
 * Finish the self consistency check
  * Met
 * Tidy this code
  * Partially met
 * Benchmark CGAL implementation against current one (JN).
  * Met - twice as slow as VTK impl.
 * Announce at UKCOMES (Timm's talk, 2 July).
  * Descoped as uninteresting to collab.
 * RESCOPE: Send e-mails out to the LB community (e.g. UKCOMES) (MB).
 * PAUSED: Research voxel file formats (MD).
 * Confirm mid project meeting (MB, RSDT)
  * Provisionally 10am Thurs?
 * Decide policy on choosing ambiguous wall/iolet intersections
  * Done

1. LRI Methods paper 
 * E-mail CRUK to write their part of the paper. (MB)
  * Met.
 * Fill a few gaps in the manuscript. (MB)
  * Met.
 * Circulate manuscript for comments. (MB)
  * Met.

1. FSG
 * Start to port the HemeLB-CHASTE script to MUSCLE. (DG)
  * Met. Made a first exploratory assessment of the script and MUSCLE. We will have to use MUSCLE in a slightly unconventional way. I will discuss it with one of the developers during my stay in the Netherlands next week.
 * Prepare poster for IEEE EMBS.
  * Met.
 * Attend IEEE EMBS.
  * Met.

1. HRS
 * FREEZE: Start study on vascular accommodation (DG)
 * FREEZE (to sprint 1.0.17): Organize Meeting with Fergus on next steps (DG).

1. PLB
 * (to be picked up once the nanomaterials project has reached the writeup stage)

1. Optimisation
 * Add relevant documentation to code (JJ)
  * Met.
 * Write up the results in paper format (JJ)
  * Partially met (60%).
 * Agree on where to submit (JJ, All)
  * Met. One of IEEE Trans Par Dist Comp / Comput Sci Disc
 * Try to get the code working on HECToR (possibly with AVX) (JJ)
  * Met. 
 * Get David Abou Chakra up to speed on the optimization project (DG,JJ,DA)
  * Met.
 * NEW: Learn SSE (DA)
  * Met.
 * NEW: Optimize SBB
  * DESCOPED.
 * NEW: Optimize LBGK DoCollide()
  * Met.

# Other
 * Provide input on CDT proposal and the associated HECToR proposal. (DG)
  * Met
 * Prepare slides for the UKCOMES meeting and join for this 1-day meeting. (TK,DG)
  * Met
 * Provide Fang and Gregor with performance data. (JJ, DG)
  * ALTERED - supply geometries instead - Met (both for the geometries and the performance data in the end)
 * Compile PPSTee on HECToR and measure performance. (JJ, DG)
  * Descoped (but still met)
 * Work on CRESTA quarterly report. (JJ)
  * Met
 * Transfer PACS data to Qatar. (MB)
  * Met. Replied to their queries, their turn to act.
 * Assess CRESTA deliverable workload. (RN)
  * Met. Nothing for WP6 and some for WP5. Contributions to be written by early September 
 * Get JYU connected to PACS server for segmentation data (RN)
  * Met.
 * Support PPStee EASC paper (JJ)
  * Met.
 * Prepare 2020 internship advert (MB,DG).
  * Met.
 * FREEZE: Assist Jens Doleschal with the CRESTA performance efforts. (JJ)
 * RESCOPED: Fix Jenkins
  * Met (except for HECToR tests).
 * FREEZE: Document config.xml format. (MB)
 * FREEZE: Define a consistent config.xml format, including versioning and a schema, and updating the setuptool to comply.
 * Work on nanomaterials (parametrize charged PEG system) (DG)
  * Met. Charged system does not converge or change much between iterations, we decided to reoptimize the uncharged system.
 * Work on MAPPER-PRACE-EGI-EUDAT use case: register files, prepare a definition document and test X.509 access. (DG)
  * Met
 * CRESTA film (RN)
  * Met.
 * NEW: prepare for Edinburgh fellowship interview (TK)
  * Met.
