<!-- Name: Report0_2_10 -->
<!-- Version: 6 -->
<!-- Author: rupert -->
## Key

* CC: Coalesced communications paper - 31st August [No change]
* PV: Physics validation paper - 13th September [1 sprint delay]
* BV: Biology validation paper - 28th September [No change]
* MS: Multiscale project - 15th November [No change]
* RH: Rheology paper - 15th November [No change]
* BM: Biomarkers paper - 31st November [No change]
* CL: Colloids project
* RM: Remodelling project
* MSC : Second MS paper on coupling - Xmas [provisional] 
* CD: CRESTA deliverables - final submission 1st October

## Goals
1. Submit the SC paper to a journal (DG)
 * Decided on JoCS after DG consulted with PVC, rolling to next sprint
1. Finish implementation of colloid cross-core travel (DH) [CL]
 * Partially met, final implementation of velocity implementation do be finished, est 2 days to complete
1. Chase sysadmins about CI purchase (MB)
 * Met; single shared mem but lower spec
1. Revise CHASTE paper (MB)
 * Not met
1. Port a script and do runs for nanoscale (DG) [other MAPPER]
 * Partially met; debugging needed
1. Commission HemeLB in Huygens (DG) [MS]
 * Not met.
1. Repeat lattice aligned cylinder runs post-BC fix (HC) [PV]
 * Met, but further problems found
1. Complete runs with off-lattice cylinder and analyse (MB, RN) [PV]
 * Partially met: script to generate done, runs blocked by above
1. Perform runs with cylindrical Womersley flow and analyse (RN, HC, MB) [PV]
 * Partially met: script to generate done, work around for setuptool cycles bug, runs blocked by above
1. Perform runs with torus and analyse (RN) [PV]
 * Not met
1. Make multiscale code compliant with HemeLB's conventions (JH, DG) [MS]
 * Descoped in favor of nanomaterial efforts.
1. Continue vascular remodeling working (MB) [RM]
 * Met
1. Study possible segmentation of LRI zebra fish eye images (MB) [RM]
 * Met
1. Carry out measurement runs for coalesced communications (JH) [CC]
 * Partially met: some runs done but no signif speedup due to IO being rate limiting step; may need "dummy IO" that just throws its data away. Bug #492 outstanding
1. Write skeleton for CC paper (JH) [CC]
 * Met
1. Work of DR12 position paper (JH)
 * Met
1. Support Fang (vis/steering) and Gregor (pre-proc/load balance) from DLR for CRESTA WP5 (JH, RN) [CD]
 * Fang has now run HemeLB + client, now studying HemeLB
1. Work out what to do for point particles next to a wall (RN, DH) [CL]
 * Not met
1. Write a few sections of PV paper (HC, RN) [PV]
 * Met: half of intro, BC exposition, new Iolet BC exposition
1. Write semantic standard for particle interchange with JYU code (RN, DG) [CL]
 * Partially met
1. Attend MAPPER meeting in Amsterdam (DG)
 * Met
1. Contribute to making MUSCLE portable to high-end supercomputers (DG)
 * Met
1. Write computational nanomaterial experiment plan (DG)
 * Met
1. Major Known Bug Count currently 31; 9 scheduled for fixing (All)
 * Partially met 7/9