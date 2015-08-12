<!-- Name: Report0_2_2 -->
<!-- Version: 7 -->
<!-- Author: jamespjh -->
## Sprint 0.2.2 report

### Goals:
1. Build performance model for HemeLB and compare to performance at small core counts: Met (DG)
  * Performance model shows good agreement with empirically measured performance although not perfect yet. Enough for SC2012.
2. Characterise performance as a function of sparseness: Met (DG)
  * Done for the three geometries considered for the SC2012 paper: pipe, bifurcation, network.
3. Generate results for first third of validation paper, running full set of lattices, kernels, and boundary conditions on a cylinder, comparing physics accuracy: Partially met (HC)
  * Preliminary runs done, full production blocked on deployment bug that could not be addressed due to annual leave of two of the developers.
4. Recommission the steering client, re-evaluate its fitness for purpose, determine amount of work involved in including in performance paper: Met (JH)
  * Recommissioned and usable for SC2012. We plan to rewrite it in Python in the future (currently coded in Java, we don't want a third language dependency).
5. Prepare 2020 Science MATLAB course for CoMPLEX, sprint 1 of 3: Partially met (MOB)
  * Not as much progress as expected due to overambitious ticket allocation.
6. Submit abstract to Palestinian conference: Met (MOB)
7. Identify a list of potential further collaborators within UCL, prioritise for contact: Missed (MOB)
  * Rescheduled to 0.2.3
8. Write up review of boundary conditions, evaluate fitness-for-purpose of current BCs: Missed (RN)
  * Some progress, goal 10 took longer than expected displacing this goal.
9. Determine if particle-on-fluid forcing is needed for the colloids project: Met (RN)
  * No one seems to do it. Decision supported with numbers.
10. Review colloid boundary conditions: Partially met (RN)
  * Discussed for inlets/outlets (particle creation/destruction). Not discussed for walls yet.
11. Correspond with Jusi Timmonenen to set up collaboration: Missed (RN)
  * Goal 10 took longer than expected displacing this goal.
12. Submit abstract to CLMS symposium: Met (JH)
13. Bug fixes and technical debt: Partially met (ALL)
  * Removed bugs found, negative progress on technical debt due to poor testing policy.

### What did go well in the Sprint?
 * Submitted two abstracts.
 * Steering client recommissioned.
 * Good progress towards SC2012.
 * Derek integrated very quickly in the team.
 * Made a start on biocolloids (literature review and coding at EPCC).

### What didn't?
 * Allowed unscheduled tasks to jump in (scalasca, setup tool)
 * We should be more disciplined with development process in order to meet more goals.
 * We should write better documentation for pieces of code developed individually. We must avoid lines of work being blocked on people being on holiday.
 * Plenty of untested code commited.

### What to do differently next time?
 * Move towards ticket estimates in order to come up with realistic Sprint allocations. We are not sure how yet, we should figure out how.
 * Don't work on unscheduled tasks despite being interesting. Tell colleagues not to go out of scope if they do.
 * Write better documentation.
 * Write more tests.
