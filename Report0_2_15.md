<!-- Name: Report0_2_15 -->
<!-- Version: 4 -->
<!-- Author: rupert -->
Derek: MS is on track, CC is delayed by one sprint as it's held on feedback from PVC.

## Goals
1. Try to set up code and benchmarks on Raven GPU System (AG).
 * Builds on Raven OK. Works with OpenMP. With OpenACC it gives loads of errors. Will work with Cray to solve them.
 * OpenMP benchmarks done, looking pretty good to 4/8 threads per MPI task.
1. Finish Colloid BCs (DH) [CL]
 * Good progress. Collision detection implemented, handlers to be done.
1. Further testing of colloids - e.g. thousands of particles (DH) [CL]
 * No progress yet.
1. Place order for CI server (MB, PC)
 * Not met; approved in principle!
1. Give and implement PV feedback (HC and ALL) [PV]
 * Met
1. Work on intro+methods apropos streamlined article (RN, MB) [PV]
 * Met
1. Define and run last few missing sims (HC, TK) [PV]
 * Met: Params chosen. Convergence runs done! Womersley still to run. Womersley done.
1. Better describe StepManager (JH) [CC]
 * Met.
1. Implement CC feedback and submit (DG) [CC]
 * Not met: held on PVC at least until next week Monday.
1. Define MS science case for paper (DG, RN, TK) [MS]
 * Met.
1. Finish velocity measuring BCs (DG, JH) [MS]
 * Basically met. However, we will have to test/validate this as a follow-up.
1. Write next draft of RSIF paper (DG) [MS]
 * Met.
1. Plan implementation of velocity imposing BC (RN) [NBC, MS]
 * No progress
1. Literature search for Phantom site BC equivalents (TK, RN) [NBC]
 * Met
1. Run simulations with LRI retina vasculature model (MB) [RM]
 * Met: Ran a simulation; realistic conditions work
1. Get pressure data from PyNS and recommission reading pressure from file in HemeLB (MB) [RH]
 * Met: Getting pressures from PyNS ok. File reading working, but a bit quirky. MB will de-quirk.
1. Implement offline computation of OSI and (possibly) TBD (MB) [RH]
 * Partially met.
1. Determine simulation parameters for paper (MB, RN, TK) [RH]
 * No progress
1. Prepare MAPPER AHM slides (DG)
 * Met. I gave a crude presentation, but seemed to get away with it ;).
1. Attend MAPPER AHM (DG)
 * Met.
1. CRESTA reporting (TK, JH)
 * Met
1. Update transfer report (HC)
 * Some progress (stapler!)
1. Review Matura design for preprocessing [CRESTA]
 * Met: feedback given to Gregor
1. New goal: get basic PyNS-HemeLB cylinder test working (DG) [MS]
 * Met. We wish to proceed to adopt this to a model specific to the right MCA.
