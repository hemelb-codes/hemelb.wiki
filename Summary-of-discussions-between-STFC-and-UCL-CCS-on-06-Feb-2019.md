## Activities and discussions 

1. We introduced Michael and Jianping to HemeLB's code, and gave them access to the hemelb-dev github repo.
2. Our focus is on very sparse systems (<<1% fluid fraction), on the scale of the entire human body. We have the full human arterial and venous trees. This requires very large core count jobs (we have been running performance benchmarks in the range of 100k to 300k cores).

3. We use our own load decomposition algorithm that avoids inter-rank communication, instead of graph partitioning schemes e.g. Parmetis (which goes out of memory at 96k cores), as the decomposition time is far too long for very sparse systems vs the improvement in load balance.

4. At present, HemeLB is a pure MPI application (no OpenMP or GPU), although Ulf Schiller and his group at Clemson University have recently been developing a separate GPU version of HemeLB.

5. We discussed the use of the OPS/OP2 DSL at length. An algorithm written using OPS or OP2 can be transpiled to MPI code, CUDA, OpenCL etc, and therefore a GPU/FPGA version (for example) could be created from the same code at no extra work.  OPS work is already being undertaken for DL_MESO, for which the communication is somewhat simpler due to it being a dense LB solver. In the case of HemeLB, we would need to use the OP2 DSL which works for unstructured meshes (a better fit to the indirect addressing HemeLB uses to describe sparse geometries).

6. If an OP2 sparse LB solver were written, it could be swapped in for HemeLB's core algorithm (while keeping the initialization, input file reading and load decomposition code the same). Advantages of this would include an easy means of getting multispeed (second order+) lattices, which are currently not possible in HemeLB due to past optimizations. These second order lattices can help with flow stability - an issue we come up against often in blood flow simulation due to the sharp velocity gradients in many input profiles.

7. Another (less invasive) means of improving stability in HemeLB's flow would be to introduce a collision kernel for the Cascaded LB method, which only requires a single speed lattice and thus would work for the current version without substantial changes. This exists (at least) for D3Q19 and D2Q27 lattices.

## Proposed next steps in collaboration between UCL CCS and STFC:

* Give Michael and Jianping accounts on the hemelb-dev github repo (DONE)
* Michael and Jianping to install HemeLB on Scafell Pike at Hartree Centre (STFC), and execute some test runs.
* Find out how much of Scafell Pike is currently available for a single run (i.e. how many cores/nodes) and whether we can be allowed to use the entire resource on some of our runs.
* Jianping to look into possibility of getting time on Chinese supercomputing resources. This is potentially very interesting for us. 
* Add Cascaded LB kernel to HemeLB to improve flow stability.
* Explore the feasibility of developing an OP2 sparse LB solver (to be slotted in to HemeLB as a replacement for its core algorithm). This might require an application for more time (such as via an eCSE proposal) than is currently available for support.
* Michael or Jianping to attend (by Skype if necessary) the HemeLB meeting at the end of May.