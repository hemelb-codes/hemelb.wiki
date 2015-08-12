<!-- Name: Report1_0_9 -->
<!-- Version: 3 -->
<!-- Author: rupert -->
# Legend
* PVR: Physics validation revision (RN,MB,TK).
 * Good Poiseuille flow result available by Thur 28th March.
* NBC: Nash Boundary Condition paper ().
 * Paused. Targeting ICMMES 2012 in May?
* LRI: LRI Methods paper (MB)
 * Submission end of April.
* FSG: Vascular remodelling (FSG) (MB, TK)
 * Focus on validation of HemeLB shear stress estimates. Exploratory.
* HRS: Heart rate sampling (DG)
* PLB: HemeLB-Palabos coupling (DG)

# Goals

1. PVR
 * Resolve wrong factor in velocities for PV runs. (RN, MB)
  * Met
 * NEW: Implement combined boundary conditions for iolets and walls for SBB and BFL
  * Met
 * Run Poiseuille flow simulations up to Re=100 (EDIT: for SBB and BFL) (RN)
  * Partially met - done up to Re=1.
 * NEW: Implement combined boundary conditions for iolets and walls for GZS and JY
  * Partially met - GZS done but buggy, JY difficult to combine with Ladd (will use best of the rest for wall/iolet sites)
 * NEW: Run Poiseuille flow simulations up to Re=100 for GZS and JY (RN)
  * Not met
 * FREEZE: Updating manuscript for pts 1,3,4 together (RN, TK)
 * FREEZE: Rebuttal for above (RN, TK)
1. LRI
 * Methods paper skeleton (MB)
  * Not met
1. FSG
 * Merge improved wall normals code (MB)
  * Met
 * Implement preliminary wall stress benchmarks (MB, TK, RN)
  * Met. First benchmark (Re=1, D=48, L = 4D) run and analysed
1. HRS
 * Prepare for NHNN meeting (DG)
  * Cancelled :(
 * DESCOPED: Bolster literature study (DG)
1. Optimisation
 * Preliminary profiling (JJ)
  * Met
 * Identify most time-consuming parts of the HemeLB code using profiling tools (e.g. PAPI). (JJ)
  * Partially met
 * Present preliminary profiling results/findings of the study. (JJ)
  * Met
1. PLB
 * Merge multiscale branch into default (DG)
  * Partially met
Other:
 * DESCOPED: Write summary of what needs doing re CI/Jenkins (MB, RN)
 * Write rotational angiography acquisition protocol document for QRSC (MB)
  * Met
 * Organise travel to CRESTA meeting (JJ, RN)
  * Met
 * NEW GOAL: Write 5 abstracts for PVC (3), James Suter and DG (DG 4.5, JJ 0.5)
  * Met (1 day)
 * NEW GOAL: Write slides for Exascale workshop talk (DG, JJ)
  * Met
 * NEW: CRESTA Quarterly reporting
  * Met
