<!-- Name: Report1_1_7 -->
<!-- Version: 6 -->
<!-- Author: miguel -->
# Legend
* FSG: Vascular remodelling (FSG) (MB)
* MDT paper
* NHNN: NHNN clinical validation (DG)
* RBF: Retinal blood flow project with ophthalmologists
* C2: CER2EBRAL - PAUSED
* LRI: Collaboration
* EXA: CRESTA related stuff.
* RBC: ARCHER project, adding deformable particles
* GIG: Grids in grids (setup tool eCSE project)

# Goals
1. GIG
 * Preliminary plan for what file formats will be used (RN)
  * Not met.
 * Sketch out new setup tool algorithm to iterate over triangles instead of points (RN).
  * Not met.
 * Convert profile file format to a YML-based one (retaining backwards compatibility). (RN)
  * Partially met.
 * FREEZE: Write an initial implementation of the algorithm. (RN)
 * FREEZE: Write unit tests for this initial implementation. (RN)
 * FREEZE: Test consistency of fluid domains between old and new versions. (RN)
 * Confirm 12th of March is OK for face-to-face meet (DG)
  * Met
1. RBC
 * Review code to date (MB)
  * Partially met.
 * Connect LBM and IBM (MA)
  * Partially met. Cells currently misaligned with flow domain.
 * Migrate RBCs from core to core (MA)
  * Partially met.
 * Figure out which core owns which mesh nodes (MA)
  * Not met.
 * Get up to speed with HemeLB (GM)
  * Partially met.
 * NEW: extend Cell object with method that checks whether Cell is inside a flow extension (flow extension locations will be loaded from XML file) (GM)
  * Not met.
 * Decide on inlet initialisation algorithm (GM, all)
  * Partially met. Discuss with Timm.
 * Prepare abstract ICCB'15 (MB)
  * Met.
 * NEW: Send Mayeul example iolet definition in setup tool (MB)
  * Met.
 * NEW: Get setup tool to write out pressure iolet info to XML file (MB)
  * Met
 * DESCOPE: Enable HG bookmarks at server level (MB, SMS)
 * FROZEN: Check how difficult it is to extend BFL to work with forcing (MB, MA)
 * FROZEN: Write to Timm, if BFL extension is required (MB)
1. RBF
 * Analyse simulations with corrected networks (MB)
  * Met
 * FREEZE: E-mail Maria Zuluaga about code not working (MB)
1. LRI 
 * Write enquiry letter for Nature Methods manuscript (MB)
  * Met.
1. NHNN
 * Write tests and docs for new velocity inlet functionality (DG)
  * In progress. I added more LADD_FAILs to the existing tests. Geometry reading tests have fundamental issues that well exceed the scope of this goal. Documentation is yet to be done, so I'll split this goal at the next meet.
 * Optimise arbitrarily-shaped velocity inlet implementation (DG)
  * Met. I now reach 4.8 MSUPS per core with D3Q15 on 3072 cores, with file velocity inlets enabled and a 13.2 million lattice site geometry. To accomplish this I 
had to add an additional setting to the decomposition weights, one which gives much heavier weights to the inlets.
 * Prepare CoMPLEX seminar (DG)
  * Descoped. Chandra became seriously ill after an emergency trip to India. I have requested postponement for this.
 * FREEZE: Recommission Ohm (DG)
1. MDT
 * Implement basic periodic boundary conditions (SMS)
  * Partially met. Testing ongoing.
 * FREEZE: Validate forcing implementation with Poiseuille flow (SMS)
 * FREEZE: Add XML configuration of forcing (SMS, MB)
 * FREEZE: Create forcing regression test
 * FREEZE: Implement more complex force fields
 * FREEZE: Benchmark with e.g. sedimentation in a pipe 
1. FSG
 * Fix BCs GTPase PDEs (MB)
  * Met.
 * FROZEN: Finish up paper with Ozzy (MB)
1. EXA
 * FROZEN: Write interface to load partitioned geometries back into Protopart (DG)
 * Finish HemeLB ensemble paper (DG)
  * Met.
1. Other
 * Finish Paper Hackathon paper (DG)
  * Not met.
 * DESCOPED: Prepare heterogeneous access document for the PRACE User Forum. (DG)
 * FREEZE: Set up autopush from entropy to GitHub  (#656) (MB)
 * FREEZE: Liase with UKCOMES to get a HemeLB repo created at !CCPForge (SMS)
 * FREEZE: Push next release to !CCPForge (MB)
 * FREEZE: List CI related maintenance tasks (all).

# Days Out
 * 2 days on supporting labour and baby-care (DG).

# Cooler
 * PAUSED: HemeLB journal club (ALL)
 * PAUSED: Reconfigure diffTest to remove numerical instability at iolets.
 * PAUSED: Configure Pascal for CI (MB)
 * PAUSED: Configure Jenkins to use new CI machine (MB)