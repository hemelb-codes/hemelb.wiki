<!-- Name: Report0_2_9 -->
<!-- Version: 7 -->
<!-- Author: miguel -->
## Goals

1. Finish implementation of colloid cross-core travel (DH) [CL]
 * Not met. Little progress. Other commitments, annual leave.
1. Clean up analysis tool to make complex analysis easier (JH) [PV].
 * Met.
1. Revise CHASTE paper (MB)
 * Not met.
1. Chase sysadmins about CI purchase (MB, JH)
 * Not met.
1. Port a script and do runs for nanoscale (DG)
 * Partially met.
1. Implement "effective radius" generation (RN) [MS]
 * Met.
1. Work on vascular remodelling (MB)
 * Met. Coding with James Osborne. Meeting with LRI people. Received some images to start playing with.
1. Prepare 3 talks for PCMTMP (DG, MB)
 * Met.
1. Attend PCMTMP (DG)
 * Met.
1. Commission HemeLB in Huygens (DG) []
 * Partially met. Needs work on fabric.
1. Prepare and give 15 minute talk during the CHIME Meeting (RN) []
 * Met.
1. Complete runs with off-lattice cylinder and Womersley flow and analyse (HC) [PV]
 * Not met. Blocked on poorly performing cylinder results. Block was resolved in last day of the sprint
1. Complete runs with square duct and torus and analyse (RN) [PV]
 * Descoping. Diverting effort to cylinder bug.
1. Write PV paper skeleton (HC) [PV]
 * Met. 
1. Follow up with Hose regarding phantom data (HC) [BV]
 * Met. We have been pointed at a very good dataset.
1. Prepare HemeLB to run in 3 comm modes: immediate, separated, coalesced (JH) [CC]
 * Met.
1. Resolve Hywel's IP situation (HC) []
 * Met. UCL owns Hywel's work.
1. Make multiscale code compliant with HemeLB's conventions (JH, DG) [MS]
 * Not met.
1. Design and implement shear stress analysis framework (MB) [PV, RH]
 * Met. 
1. Finish debugging Junk&Yang BC (MB) [PV]
 * Met.
1. Write skeleton for Interface Focus multiscale paper (DG) [MS1]
 * Met.
1. Prepare tech debt metric: known bug count, KBC (JH)
 * Met.
1. Fix critical bugs as defined by KBC (All)
 * Met. Regression in Planck and CI build in HECToR working again.
1. (Goal added later in the sprint) Fix broken pressure boundary condition (All) [PV]
 * Met.


## HECToR tips
1. MPI I/O + Lustre: we are using it suboptimally. All the I/O cores are reading at the same time but MPI I/O is not aware. It would be more efficient to use a collective MPI file read (with a MPI communicator made of I/O cores).
1. Striping in Lustre: can be done on a per folder basis or using a touch-like Lustre command.


## What went well
1. We reacted to a difficult bug quickly. Major blocker for PV.
1. Descoped overambitious benchmark in PV in order to meet schedule (backward facing step).

## What went badly
1. Close call to near duplication of work.

## What to do differently
1. All lines of work ticketed with CCs to relevant people.
