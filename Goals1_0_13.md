<!-- Name: Goals1_0_13 -->
<!-- Version: 8 -->
<!-- Author: miguel -->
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
 * Rerun SBB BFL up to Re=300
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
 * Begin validation
 * Run simulations with new dataset

1. Stress Validation - BLOCKED on PV
 * DESCOPED: Compare SBB and BFL for shear stress (MB)
 * DESCOPED: Integrate shear stress analysis code with PV analysis code (MB)

1. FSG
 * DESCOPED: Install codes in HECToR, for MAPPER collaboration (MB)
 * Now that MUSCLE is installed, install MTO in HECToR, for MAPPER collaboration (DG)

1. HRS
 * Improve and share research work plan for CoMPLEXER (DG) 
 * Start study on vascular accomodation (DG) + Optional: Apply for a UCL small fund grant for this project (DG)

1. Optimisation
 * Measure single socket performance on original version.
 * Measure single socket performance on SSE version.
 * Compare previous
 * Rewrite CalculatedFEq to enable loop unrolling/vectorising.
 * Add some tests (MB, JJ)

1. RSDT setuptool
 * Voxelise something simple with CGAL, start with the provided cylinder (JN).
 * Benchmark CGAL implementation against current one.
 * PAUSED: Research voxel file formats (MD).
 * NEW: Copy wiki from rsdt github repo (JN)
 * NEW: Setup mid project meeting (MB)

Other:
 * Get JYU connected to PACS server for segmentation data (RN, JJ)
 * Assist Jens Doleschal with the CRESTA performance efforts. (JJ)
 * Attend CRESTA meetings (22, 23 May) (JJ, DG)
 * Fix Jenkins
 * Sort out a PPSTee branch for Gregor (RN)
 * Get hitched - back 28th May (RN)
 * Document and clean up config.xml format.
 * Prepare poster for Crick postdoc retreat. (MB)
 * Prepare Seasonal School talks on AHE/QCG and MPWide (DG)
 * Prepare Seasonal School nanomaterials demonstration (DG)
 * Review RSDT proposals (MB)
 * Prepare cover image for Peter's book (MB)
 * Attend CoMPLEX conference (MB)
 * Attend Crick postdoc retreat (MB)
 * Meet Matt Clarkson about NifTK medical imaging platform (MB)
 * NEW: Send Matt Clarkson a DICOM dataset for segmentation and surface reconstruction.