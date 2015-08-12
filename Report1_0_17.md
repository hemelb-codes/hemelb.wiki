<!-- Name: Report1_0_17 -->
<!-- Version: 4 -->
<!-- Author: rupert -->
# Legend
* PVR: Physics validation revision (RN,MB,TK) 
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
 * Updating manuscript for Poiseuille results (RN, TK)
  * Met.
 * Updating manuscript for Womersley results (RN, TK)
  * Met.
 * Rebuttal (RN, TK)
  * Partially met.
 * RESCOPED: Example of torus run is being considered.
 * FROZEN: Finish Virtual site BC implementation & testing.

1. RSDT setuptool
 * (JN is away for one week and a day)
 * Send e-mails out to the LB community (e.g. UKCOMES) (MB, TK)
  * Descoped due to lack of interest
 * NEW: Include reference in Rupert's talk at ICMMES'13 (RN)
  * Met
 * Test and Merge CGAL Setuptool (MB)
  * Partially met. Need to remove non manifold edges
 * Write up report/documentation on the work being done (JN).
  * Not met
 * PAUSED: Research voxel file formats (MD).
  
1. LRI Methods paper 
 * Obtain and incorporate feedback from the co-authors. (MB)
  * Met
 * Modify the model based on feedback from experiments. (MB)
  * Little progress.

1. FSG
 * Write a prototype MUSCLE-based coupling script and test it. (DG)
  * DESCOPED, MUSCLE appears to be unsuitable for this purpose.
 * Work with James Osborne. (1day, MB)
  * Met.
 * NEW: Set up Fabric on Roley, test HemeLB submissions on HECToR through Fabric. (DG)
  * Part met

1. HRS
 * Finish stipend negotiations, get job advert out (MB,DG)
  * Met
 * FREEZE: Start study on vascular accommodation (DG)
 * FREEZE: Organize Meeting with Fergus on next steps (DG).

1. PLB
 * (to be picked up once the nanomaterials project has reached the writeup stage)

1. Optimisation
 * Write up the results in paper format (JJ)
  * Met.
 * Measure some performance results of the SSE code on HECToR (JJ)
  * Met.
 * Familiarize with AVX. (DA)
  * Met
 * Reoptimize HemeLB using AVX instead of SSE. (DA)
  * Part met; testing needs to be done
 * Arrange access for David to an AVX-enabled node (DG)
  * Met. David uses Oppenheimer now.
 * Locate new candidate functions for optimization (DG,JJ)
  * Some searching done; no strong candidates

# Other
 * Transfer PACS data to Qatar. (MB)
  * Met for the time being.
 * Re-enable HECToR builds in Jenkins. (MB)
  * Met
 * Prepare vectorization build in Jenkins. (JJ,MB)
  * Met
 * FREEZE: Assist Jens Doleschal with the CRESTA performance efforts. (JJ)
 * FREEZE: Document config.xml format. (MB)
 * FREEZE: Define a consistent config.xml format, including versioning and a schema, and updating the setuptool to comply.
 * Work on nanomaterials (parametrize charged PEG system) (DG)
  * Met. Work has been done, but still no convergence. I now switched to different approaches.
 * Work on MAPPER-PRACE-EGI-EUDAT use case: test EUDAT data staging (DG)
  * Not yet met.
 * Attend Daresbury Summer School (DA, 5 days)
  * Met.
 * Visit to the Netherlands to work on MPWide (DG, 5 days)
  * Met.
 * Work on cardiac electrophysiology project (MB, 2 days)
  * Met
 * Work with Werner Dubitzky on the MAPPER Foresight study (DG, 1 day)
  * Met.
 * Prepare slides for Peter (DG)
  * Met.
 * Do a retrospective meeting next sprint. (ALL)
  * Met
 * NEW: Go to ICMMES'13 (23-26 July)
  * Met
 * NEW: Prepare talks for ICMMES'13
  * Met
 * NEW: Contribute to the MAPPER Foresight Study (DG)
  * Met