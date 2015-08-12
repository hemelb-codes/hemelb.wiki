<!-- Name: Report0_2_5 -->
<!-- Version: 1 -->
<!-- Author: derek -->
## Sprint report for 0.2.5

### Goals
1. Nag Rieken (JH) 
* Met: We nagged them, and know what to do next
1. Add force extraction (MB) 
* Partially met
1. Write Poiseuille flow comparison (MB) 
* Partially met
1. Investigate accurate boundary conditions for shear-stress calculation (MB)
* Not met. This is blocked by the Poiseuille flow.
1. Hermit paperwork (All)
* Met. Sent out last Monday.
1. Meet Jussi (All)
* Met.
1. Write talk for PARA2012 (RN)
* Not met.
1. Add option for extracting hydrodynamic variables at the surface (RN)
* Not met. It requires a major redesign to make this possible, as there is currently no way to query the status of a site.
1. Multiple comms / timestep design (DH, HC, RN)
* Partially met. A candidate design has been made. Only needs to be reviewed still.
1. Consume info from colloid configuration (DH)
* Unknown. Haven't spoken to Dan yet.
1. Arrange colloids all-hands meeting (RN)
* Met.
1. Close the sc_benchmarking branch (JH)
* Met.
1. Physics paper preliminary results review (HC)
* Met.
1. Physics paper run plan (RN, HC)
* Partially met. Candidate run plan written, awaiting approval.
1. Begin work on coalesced comms & phased broadcast article (HC,JH,DG)
* Met. HC, JH, DG agreed to a rough work plan for the paper. JH is taking up initial programming tasks.
1. Understand PYNS and work out a design for using with HemeLB (DG)
* Met. Developed a Python API for MPWide and examined PyNS in detail.
1. Research and design a velocity-based inlet BC (JH)
* Partially met. Research done, design to be done.
1. Investigate and design connection between HemeLB and DLR steering client (JH)
* Not Met. Nagged the DLR people twice, will continue this this afternoon. 
1. Preliminary planning for Dublin school (JH)
* Met.
1. Implement MPWide-based intercommunicator (DG)
* Not met. MPWide has been added to HemeLB. This task is bigger than expected, as we also need orchestration mechanisms for the multiscale runs.
1. Bugs and tech-debt (All)
* Minor progress.


### What did go well in the sprint?

* Meeting with Jussi Timonen was a success. RN did a good job organizing it.
* Team is well focused on making direct progress, spending maximal time on tasks directly to leading to papers.

### What didn't?

* Less successful in terms of fraction of goals met.
* Large number of whole-day distractions, due to the full-day Jussi meeting, and the sprint being a day shorter than planned.
* Too much process, not enough getting on with things. We should try to reduce the number of work-time distractions, and focus it more on scrum meetings.
* We've had some issues with accurately communicating our plans and work to Peter. We are considering to revise the biweekly meeting process, but it increases the overhead by one additional meeting so we do not do that at this point.