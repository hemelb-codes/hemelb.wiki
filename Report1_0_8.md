<!-- Name: Report1_0_8 -->
<!-- Version: 2 -->
<!-- Author: derek -->
# Legend
* PVR: Physics validation revision 
 * Poiseuille flow runs done by Thur 14th March
* NBC: Nash Boundary Condition paper (RN 80%).
 * Submit abstract to DSFD (5th March).
* LRI: Traction estimates for LRI (MOB 80%).
* FSG: Vascular remodelling (FSG) (MOB 20%).
 * Find and submit to biomedical eng. conference.
* HRS: Heart rate sampling (DG 50%).
* PLB: HemeLB-Palabos coupling (DG 50%)

# Goals

1. PVR
 * Run plug flow simulations up to Re=100 (RN)
  * Partially met. Part of the runs completed, magnitudes need double-checking.
 * If previous looks right, implement parabolic velocity profile at inlet (RN)
  * Met, but magnitudes need double-checking.
 * FREEZE: Updating manuscript for pts 1,3,4 together (RN, TK)
 * FREEZE: Rebuttal for above (RN, TK)
1. LRI
 * DESCOPED: ~~Methods paper skeleton (MB)~~
1. FSG
 * Merge improved wall normals code (MB)
  * Partially Met.
 * Implement wall stress benchmarks (MB, TK, RN)
  * Not Met (Miguel swamped by 2020 Science obligations & The Prince Of Wales).
1. HRS
 * Follow up on NHNN visit and plan meeting with M. Smith (RN, DG)
  * Met. Will have a meeting on the 22nd March.
 * Prepare and deliver 10' talk (DG)
  * Met.
1. Optimisation
 * Learn how to do geometry discretisation (JJ, RN)
  * Met. 
 * Preliminary profiling (JJ)
  * Partially Met. First HemeLB results from Legion, Oppenheimer, AU-machine.
 * Correspond with David Lecombier (JJ)
  * Met, we're in for the meeting.
1. PLB
 * Plan how to merge multiscale branch back in (DG)
  * Met.
Other:
 * DESCOPE: ~~Write summary of what needs doing re CI/Jenkins (RN, MB)~~
 * Days off: 2xMB, 1xDG
  * Done.
 * CRESTA call on Monday (JJ, RN)
  * Met.
 * Prepare EUDAT talks (DG)
  * Met.
 * Revise ICCS paper (DG)
  * Met.
 * Pre 2020 Science EAB noise (MB)
  * Met.
 * Finish v1 of nanomaterial simulation framework (DG)
  * Met.
 * NEW GOAL: Write rotational angiography acquisition protocol document for QRSC (MB)
  * Not Met.
 * Support Gregor Matura to get HemeLB running (RN)
  * Met. Found and mitigated a nasty GCC compiler bug concerning diamond-shaped virtual base class hierarchies.
 * Improve usability/sanity of the HemeLB initialization routines to enable velocity inlets. (RN)
  * Met, further techbedt work required here.
 * NEW GOAL: Organise travel to CRESTA meeting (JJ)
  * Partially Met.