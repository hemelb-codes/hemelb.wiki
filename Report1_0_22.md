<!-- Name: Report1_0_22 -->
<!-- Version: 2 -->
<!-- Author: derek -->
# Legend
* LRI: LRI Methods paper (MB)
* FSG: Vascular remodelling (FSG) (MB, TK)
 * Focus on validation of HemeLB shear stress estimates. Short communication.
 * MAPPER collaboration
* MDT paper
* NHNN Intership (AJ)
* HRS: Heart rate sampling (DG)
* PLB: HemeLB-Palabos coupling (DG)
* LBC : HemeLB-Chaste couplinig (MB, DG)
* NBC: Nash Boundary Condition paper ().
 * Paused.
* RBF: Retinal blood flow project with ophthalmologists
* C2: CER2EBRAL

1. RBF

1. NHNN
 * Compile HemeLB, tools & setup tool on Linux box (AJ)
  * Met.
 * Create a gmy file from one of the segmentations (AJ)
  * Met.
 * Run example HemeLB sim and and convert output to .vtu (AJ)
  * Met.
 * Learn about the property extraction framework and extract a range of properties (AJ)
  * Partially met.
 * Learn how to make sure a LB simulation is stable (AJ, RN)
  * Not met.
 * Get AJ onto PACS server -- don't try hard! (AJ, RN)
  * Not met.
 * Try GIMIAS on old NHNN data two more times (AJ)
  * Met.
 * Arrange meeting and meet Fergus & Chandra (ALL)
  * Met.

  
1. HRS
 * Arrange meeting with Patricia Munroe about the BRIGHT study and 24-hour pressure measurements (DG)
  * Not met.
 * Read up more on related literature (DG)
  * Partially met.

1. LRI Methods paper 
 * Read and comment on Miguel's draft (RN, DG, TK)
  * Partially met.

1. MDT
 * Sanify the XML parsing (RN)
  * Sort out unit conversion in XML files 
   * Partially met. Units are now consistent and checkable, but conversion is not working yet.
  * Define a consistent config.xml format, including versioning.
   * Met.
  * Thoroughly unittest XML reading/writing
   * Partially met.
  * Document config.xml format. 
   * Met.
 * Implement forcing on fluid using Guo's method (RN)
  * Not met, SMS will do it.
 * Pending: Investigate and fix particle leaks at boundaries
 * Pending: Implement more complex force fields
 * Pending: Benchmark with e.g. sedimentation in a pipe


1. C2
 * Get SILK and PED stent designs (DG)
  * Not met.
 * Make start on 3D-3D coupling (DG)
  * Met.

1. Optimisation
 * Write a first draft / skeleton of the decomposition paper (DG)
  * Partially met.
 * DESCOPED: Decide on destination of the new performance work (DG, all)

1. LBC
 * Plug HECToR-based HemeLB into HemeLB-Chaste workflow (DG)
  * Not met.

=Other=
 * Update the setuptool to produce minimal working XML (not cycles) (RN)
  * Met.
 * Fellowship proposal (DG, 1day)
  * Not met.
 * Nanomaterials:
  * Manage production runs. (DG)
   * Met.
  * Improve FabMD (DG)
   * Partially met.
 * Attend PRACE meeting (1 day)
  * Met.
 * Revise MPWide for JORS (DG)
  * Met.
 * Attend CRESTA WP5 & WP6 telco (RN)
  * Partially met.
 * Attend TWO PhD interview (AJ)
  * Met.
 * NEW GOAL: Do MAPPER Bureaucracy, WP4 report, contribute to sustainability report (DG)
  * Met.
 * NEW GOAL: Meet with Golgio (RN,DG)
  * Met.
 * NEW GOAL: Prepare HemeLB visualization (RN)
  * Partially met.

=Cooler=
 * PAUSED: Define release policy - suggest "release on submitting paper + bug fixes". (ALL+PVC)
 * PAUSED: OK full history release policy
 * PAUSED: Push next release to GitHub. (RN)
 * MET: #627 Enforce XML and CMake consistency (error if not) (RN)
 * PAUSED: Work on cardiac electrophysiology project - analyse new data (MB)

