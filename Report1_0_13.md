<!-- Name: Report1_0_13 -->
<!-- Version: 8 -->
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
 * BLOCKED: Finish Virtual site BC implementation & testing
 * BLOCKED: Rerun SBB BFL up to Re=300
 * BLOCKED: Fix GZS/inlet BC (RN)
 * BLOCKED: Run Poiseuille flow simulations up to Re=300 for GZS (RN)
 * BLOCKED: Run with BFL and JY (RN, MB)
 * DESCOPED: If results good, run up to Re=1000 or as high as possible (RN)
 * DESCOPED: Updating manuscript for Poiseuille results (RN, TK)
 * DESCOPED: Rebuttal for above (RN, TK)

1. PLB
 * Locate and define the exact data fields to be collected and exchanged by the multiscale code (DG)
 * Review the design of the multiscale implementation and assess whether changes are needed to accomodate this new scenario. (DG)

1. LRI Methods paper (MB)
 * Define validation methods
  * Not met
 * Begin validation
  * Not met
 * Run simulations with new dataset
  * Met.

1. Stress Validation - BLOCKED on PV
 * DESCOPED: Compare SBB and BFL for shear stress (MB)
 * DESCOPED: Integrate shear stress analysis code with PV analysis code (MB)

1. FSG
 * DESCOPED: Install codes in HECToR, for MAPPER collaboration (MB)
 * Now that MUSCLE is installed, install MTO in HECToR, for MAPPER collaboration (DG)
  * Not met due to illness and other personal circumstances.

1. HRS
 * Improve and share research work plan for CoMPLEXER (DG)
  * Met
 * Start study on vascular accomodation (DG) + Optional: Apply for a UCL small fund grant for this project (DG)
  * Not met due to illness and other personal circumstances.

1. Optimisation
 * Measure single socket performance on original version.
  * Met
 * Measure single socket performance on SSE version.
  * Met.
 * Compare previous
  * Met. 30% faster on the vectorised functions. 15-17% overall
 * Rewrite CalculatedFEq to enable loop unrolling/vectorising.
  * Met
 * Add some tests (MB, JJ)
  * Not met

1. RSDT setuptool
 * Voxelise something simple with CGAL, start with the provided cylinder (JN).
  * Partially met. Tidying up required and self-consistency check implementation.
 * Benchmark CGAL implementation against current one.
  * Recoped. JN will try if time allows.
 * PAUSED: Research voxel file formats (MD).
 * NEW: Copy wiki from rsdt github repo (JN)
 * NEW: Setup mid project meeting (MB)

Other:
 * Get JYU connected to PACS server for segmentation data (RN, JJ)
  * Not met.
 * Assist Jens Doleschal with the CRESTA performance efforts. (JJ)
  * Some progress
 * Attend CRESTA meetings (22, 23 May) (JJ, DG)
  * Met.
 * Fix Jenkins
  * Not met.
 * Sort out a PPSTee branch for Gregor (RN)
  * Not met.
 * Get hitched - back 28th May (RN)
  * Met.
 * Document and clean up config.xml format.
  * Not met.
 * Prepare poster for Crick postdoc retreat. (MB)
  * Met
 * Prepare Seasonal School talks on AHE/QCG and MPWide (DG)
  * Partially met. Not fully met due to illness and other personal circumstances.
 * Prepare Seasonal School nanomaterials demonstration (DG)
  * Not met. May be descoped as Stefan is on paternity leave.
 * Review RSDT proposals (MB)
  * Met
 * Prepare cover image for Peter's book (MB)
  * Met
 * Attend CoMPLEX conference (MB)
  * Met
 * Attend Crick postdoc retreat (MB)
  * Met
 * Meet Matt Clarkson about NifTK medical imaging platform (MB)
  * Met
 * NEW: Send Matt Clarkson a DICOM dataset for segmentation and surface reconstruction.
  * Met
