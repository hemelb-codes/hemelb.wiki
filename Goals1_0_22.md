<!-- Name: Goals1_0_22 -->
<!-- Version: 1 -->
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
 * Create a gmy file from one of the segmentations (AJ)
 * Run example HemeLB sim and and convert output to .vtu (AJ)
 * Learn about the property extraction framework and extract a range of properties (AJ)
 * Learn how to make sure a LB simulation is stable (AJ, RN)
 * Get AJ onto PACS server -- don't try hard! (AJ, RN)
 * Try GIMIAS on old NHNN data two more times (AJ)
 * Arrange meeting and meet Fergus & Chandra (ALL)

  
1. HRS
 * Arrange meeting with Patricia Munroe about the BRIGHT study and 24-hour pressure measurements (DG)
 * Read up more on related literature (DG)

1. LRI Methods paper 
 * Read and comment on Miguel's draft (RN, DG, TK)

1. MDT
 * Sanify the XML parsing (RN)
  * Sort out unit conversion in XML files 
  * Define a consistent config.xml format, including versioning
  * Thoroughly unittest XML reading/writing
  * Document config.xml format. 
 * Implement forcing on fluid using Guo's method (RN)
 * Pending: Investigate and fix particle leaks at boundaries
 * Pending: Implement more complex force fields
 * Pending: Benchmark with e.g. sedimentation in a pipe


1. C2
 * Get SILK and PED stent designs (DG)
 * Make start on 3D-3D coupling (DG)

1. Optimisation
 * Write a first draft / skeleton of the decomposition paper (DG)
 * Decide on destination of the new performance work (DG, all)

1. LBC
 * Plug HECToR-based HemeLB into HemeLB-Chaste workflow (DG)

=Other=
 * BLOCKED: Update the setuptool to produce minimal working XML (not cycles) (RN)
 * Fellowship proposal (DG, 1day)
 * Nanomaterials:
  * Manage production runs. (DG)
  * Improve FabMD (DG)
 * Attend PRACE meeting (1 day)
 * Revise MPWide for JORS (DG)
 * Attend CRESTA WP6 telco (RN)

=Cooler=
 * FREEZE: Update the setuptool to comply with new XML
 * PAUSED: Define release policy - suggest "release on submitting paper + bug fixes". (ALL+PVC)
 * PAUSED: OK full history release policy
 * PAUSED: Push next release to GitHub. (RN)
 * PAUSED: #627 Enforce XML and CMake consistency (error if not) (MB)
 * PAUSED: Work on cardiac electrophysiology project - analyse new data (MB)

