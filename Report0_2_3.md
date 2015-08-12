<!-- Name: Report0_2_3 -->
<!-- Version: 4 -->
<!-- Author: rupert -->
## Sprint report for 0.2.3

This cycle we encountered a significant problem when running large, sparse problems at high core count on Hector, during the domain decomposition step, which was causing some of the nodes to run out of RAM and crash. As this was blocking progress towards the Supercomputing paper, we prioritised solving this. We diagnosed the problem as occurring when passing the results of the ParMETIS optimization between cores: we were solving this simply by passing a list of ALL needed moves around, not only the minimum set of moves. A more complex algorithm had to be constructed and tested which took up a large amount of time, causing a relatively high number of missed goals.

### Goals
1. SC2012: obtain visualisation performance measurements (DG)
	* Met, but need to repeat for error bars
1. SC2012: obtain steering performance measurements (JH)
	* Partially met: dummy steering client created and working in HECToR up to 512cores, ready for production
1. SC2012: write and submit paper (DG, JH)
	* Partially met: deadline extended, using extra time to include steering
1. Write up LB boundary conditions literature review (RN)
      * Missed
1. Biocolloids: add problem description to current XML file (DH)
	* Unknown. Some progress but DH didn't report before going on leave
1. Biocolloids: add output in a similar way to property extraction framework (DH)
	* Unknown
1. Install HemeLB in Marigold (RIKEN preparatory system) (JH)
	* Missed: Code rolled out, failures at link time.
1. Prepare 2020 Science MATLAB course for CoMPLEX: sprint 2 of 3 (MB)
	* Partially met. Had to divert effort to SC bug.
1. Identify a list of potential further collaborators within UCL (MB)
	 * Met: GIMIAS, Finns (RN), Cancer Research UK (MB)
1. Vascular remodelling: extend HemeLB output with forces exerted on geometry surface (MB, RN)
	 * Missed: had to divert effort on SC bug.
1. Generalised-Newtonian rheology: find boundary conditions that improve shear stress estimates close to the wall (MB, RN)
	* Missed: we unscheduled this early in the sprint
1. Generate results for first third of validation paper, running full set of lattices, kernels, and boundary conditions on a cylinder, comparing physics accuracy (HC)
	 * Partially met: Runs completed but the data has not been analysed.
1. Download GIMIAS and evaluate its integration with HemeLB (HC)
	 * Partially met: Downloaded and installed. Challenging user interface.
1. @neurist literature review (HC)
	 * Met: Report circulated.
1. Write CoMPLEX summer project proposal (ALL)
      * Missed.
1. Bug fixes and technical debt (ALL)
    *  We identified and solved (HC+MB) the decomposition bug mentioned above. We also added more unit testing and solved a minor issue in output file format (RN).

### What did go well in the Sprint?
*     SC paper on track.
*     Good team working.
*     Flexibility to accommodate requirement changes.
*     Unit testing being embraced.

### What didn't?
*     SC paper hand over could have been better between DG and JH.
*     We should have redesigned the sprint when we heard about SC extension.
*     Geometry reader needs refactoring and unit testing.
