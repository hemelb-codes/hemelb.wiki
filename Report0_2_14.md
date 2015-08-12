<!-- Name: Report0_2_14 -->
<!-- Version: 11 -->
<!-- Author: dholmes -->
### Goals
1. Place order for CI server (MB, PC)
 * Not met. Peter is away for a few weeks.
1. Review design [wiki:ColloidBoundaryConditions] (#557) (RN) [CL]
 * Met.
1. Implement [wiki:ColloidBoundaryConditions] (#557) (DH) [CL]
 * Partially met - ongoing. 
1. Test Output of Colloids (DH) [CL]
 * Met - simple test cases (3 particles, either 3 or 15 ranks) pass. 
1. Continue investigations on hybrid parallelisation (AG) [CRESTA]
 * OpenMP test case turned out 10x slower with small datasets, but results more sensible with larger datasets.
   With larger data sets 2 threads vs. 1 threads has roughly equal performance.
1. Finish run scripts, perform runs with torus and analyse (RN) [PV]
 * Partially met: run scripts finished, runs have yet to be performed in full.
1. Write up PV paper (HC) [PV]
 * Largely met. Advanced version written, but not submission-ready yet.
1. Write up CC paper (DG) [CC]
 * Partially met. Circulated a draft, require some input from Hywel before this is ready for submission.
1. Write VPH presentations (MB)
 * Met.
1. Attend VPH 2012 (All)
 * Met.
1. Host Alan Gray, 24th September (All)
 * Met.
1. Implement velocity based BCs (DG) [MS]
 * Partially met. We did get the coupling with PyNS working for the demo, but the vel BCs are still in progress.
1. Run simulations with LRI retina vasculature model (MB) [RM]
 * Partially met. Surface file for the full model is apparently 5GB, which causes major complexities (parallel VTK required?).
1. Write CRESTA newsletter article about HemeLB (TK) [CRESTA]
 * Met.
1. Give a talk about LB parameter choices, 27th September 10am (TK)
 * Met.
1. Plan work on rheology paper over next 6 weeks (MB, RN) [RH]
 * Met. MB to circulate Friday
1. Write response to the third review of the UPO proposal (DG)
 * Met. Added mid-sprint.

### What went well
* Established several interesting collaborations during VPH.
* Considerable progress on PV, we now have a workable draft. Very good progress considering work hours available.

### What went badly
* Sprint was heavily disrupted due to a large number of meetings.
* Hywel "misunderestimated" the work required towards PV submission, overlooked the presence of several large meetings in this sprint.
