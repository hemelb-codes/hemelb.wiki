<!-- Name: CrestaBenchmarks -->
<!-- Version: 6 -->
<!-- Author: rupert -->
# CRESTA Benchmark Questions

## Q1. Your name?
Rupert Nash, James Hetherington

## Q2. Your application?
HemeLB (Hemodynamics with Lattice Boltzmann)


## Q3. What are the key algorithms which determine the scaling of your application?  Please provide as much detail as possible, for example:
 - the programming model,
 - the language,
 - the impact on scaling of the algorithm,
 - the effect of different problem sizes,
 - the communication patterns utilised.

HemeLB is written in C++ and currently is flat MPI, but we will be implementing a hybrid MPI/OpenMP version in the early part of CRESTA. It contains several parts: 1, the core LBM; 2, the renderer; 3, the steering; 4, IO; and 5, inlet/outlet boundary conditions.

1) As it is a lattice-Boltzmann code; this implies several things:
- the simulation domain is made up of regularly spaced sites
- the state of a site at time t+∆t is a function only of that site and its neighbours at time t
The communication patterns are therefore between neighbouring domains only. HemeLB however does not operate on a simple rectangular domain: since for blood flow applications only a small fraction (5–10%) of the space spanned by the vessels is typically occupied by fluid, we only create sites within the fluid. This is therefore not a simple cartesian pattern as often used by LB implementations.

2) The renderer has a more complex communication pattern. At the moment we use a binary tree pattern of non-blocking send/recv calls to composite the final image over a number of timesteps O(log(p)). This leverages a coalesced communication system we have implemented within the code.

3) The steering component effectively has to broadcast its data to all MPI tasks. To avoid the poor scaling of collectives, we use the same machinery used by the renderer but in reverse to pass the steered parameters to the tasks that require it.

4) For writing snapshots, we use MPIO. Each MPI task writes a record for each fluid site it holds to a buffer which is then sent to file through MPIO in a fairly simple way (MPI_File_write_all)

5) The inlet/outlet BCs are sent asynchronously from the master task to all the workers that need an individual in/outlet's data.

We note that we hope to refine points 2 and 3 through our work in WP5.

## Q4. Please indicate which, if any, third-party libraries you utilise in these algorithms.

We use ParMETIS during the initial domain decomposition only.


## Q5a. Do you already have a benchmark framework which tests these algorithms?  Please explain if this benchmark runs the complete application or whether it is possible to just run these key computational algorithms.

We currently do not have robust benchmarks, but are actively engaged with development of whole-application performance measurement benchmarks. We hope to develop key-algorithm benchmarks ourselves in the near future, covering both the scientific kernel and the visualisation and steering components, which are also expensive in terms of both communication and computation.

## Q5b. If so, would you be able to provide us with the benchmarks?  Are there any licence restrictions on the re-use of this code?


## Q6. Do you use, or know of, any third-party benchmarks which provide a good indication of your application's performance?

No

## Q7. If you do not have an existing benchmark, would you be able to provide us with the computational kernel of your code and instructions on how it is used, such that we could turn this into a representative benchmark?

As stated in Q5a above, we are currently engaged with development of benchmarks ourselves. We do not wish to pass this objective over in its entirety to CRESTA collaborators, but would expect to be involved in integration of our work into a CRESTA benchmark suite as part of our contribution to CRESTA as a co-design application.

## Q8. Looking towards the future, do you see the algorithms your application uses changing significantly?  Which other algorithms would you like to see included in the benchmark suite in order to help your design process?

We do not see the algorithms themselves changing, but the implementations will change at least somewhat during the hybridisation process.

One of the largest limitations on LB performance is currently the memory bandwidth between cores and RAM. We would like to see benchmarks that stress this component of architectures and coping technologies such as prefetching etc. Depending on implementation, LB codes either read a contiguous part of an array and write to a non-contiguous, scattered part or vice-versa; we would like to see benchmarks that have comparable characteristics.


## Q9. Do you have any other comments or information which may be useful in us producing the benchmark suite?

As stated above, we would expect to be actively involved in integration of our benchmarks into the suite, at both the development and review levels. We plan for our whole-application level performance measurement capabilities to be complete in the first quarter of 2011, a time scale which should be compatible with the CRESTA deliverable. James Hetherington would hope, at the beginning of 2012, to identify and meet a developer within the benchmark team, and work closely with this individual to develop this part of the benchmark.
