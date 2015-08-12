<!-- Name: Report0_2_1 -->
<!-- Version: 10 -->
<!-- Author: hywel -->
## Sprint 0.2.1 Report

Sprint 0.2.1 was our first sprint using the Scrum process.

Goals:

1. Remove single built-in cardiovascular cycle from HemeLB (JH)
  * Inlets and outlets with variable cycle lengths and wave-shapes are now possible.
  * This was a prerequisite for moving forward with multiscale.
2. Prepare HemeLB intercommunicator infrastructure towards multiscale simulation: Met (JH)
3. Gather data needed for Performance paper: Met (JH+DG)
  * We are not yet data-complete for the performance paper.
  * We made good progress towards the paper, and are on track for a submission.
  * We will come up with a more clearly defined description of our expected progress for the next milestone.
4. Implement D3Q19 and D3Q27 in HemeLB: Met (HC+RN)
  * This has been a long road over many milestones, but is now ready to use.
5. Validate HemeLB works with all combinations of lattices and kernels: Met (HC)
  * We do not cover one of these cases (Multiple relaxation time kernel with D3Q27)
  * We do not see this one excluded case as a priority
  * We have ended up implementing an additional form of the entropic LB kernel due to a misunderstanding over whether our existing form was working correctly.
6. Literature review of boundary conditions: Met (RN)
  * We have a comprehensive review of boundary conditions.
  * We will write this up as an internal report which can be re-used for paper introductions. Expect to circulate this midweek.
7. Prepare for 2020 science external advisory board (EAB) : Met (MOB + JH)
  * We produced two posters and contributed slides for the group presentation. Both were well received.
  * We are waiting for feedback from the EAB.
8. Prepare non-Newtonian rheology abstract for VPH 2012 : Met (MOB)
  * The abstract was successfully submitted. It should be a good starting point for a complete journal article. 
9. On-board the EPCC collaborators in preparation for the magnetic particles project: Met (RN)
10. Bug fixes and technical debt (All)
  * We fixed and resolved a number of bugs and technical debt issues with HemeLB, as usual.