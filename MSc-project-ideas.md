## EPCC MSc in HPC (with data science)

From course organisers:
> At this stage we are only looking for a rough outline, i.e. a paragraph or two; students have all of semester 2 to flesh out details. We are particularly interested in projects for the data science students; note that their's is an MSc in HPC *with* Data Science, so although this encompasses "pure" data science projects, it also includes HPC projects with a data slant, e.g. parallel IO, analysing large data sets, visualisation etc.

* Sort out the in situ vis

* Add definition of property extraction stuff to setup tool. Possibly using VMTK and other cleverness to select normal planes, centrelines etc. See code added [here](https://github.com/UCL-CCS/hemelb-dev/commit/6de76465a5646f1cd947429e0b2a2cd9f0674bfe)

* Do both and have online def on property extraction.

* OpenMP hybrid parallelisation


HemeLB (https://github.com/UCL/hemelb) is a lattice Boltzmann based computational fluid dynamics package, optimised for simulation of blood vessels. It is written in C++ while the supporting tools are written in Python. The application scales to over 100,000 cores for large enough problems. There are several possible projects available and I am happy to discuss your ideas.
 * HemeLB includes an in situ visualisation component that can render the flow field as the simulation executes and either stream images to disk or to a connected client. However this is done with a simple, custom renderer with few features. We are looking to remove this and replace it with a true visualisation library, such as VTK/Paraview. This work would require strong C++ programming skills.

* HemeLB has a feature which allows the extraction of subsets of the full flow field (which is potentially extremely large) using simple geometric shapes such as planes and lines. These must currently be specified by hand writing an XML input file specifying coordinates or by writing an ad hoc script. HemeLB also has a setup tool which lets the user import a 3D model of a vessel network, specify the region of interest and define inlet and outlet properties. We would be like to add features to this tool to help the user specify where to extract data and move towards automating this. This could include use of VMTK (Vascular Modeling Toolkit, http://www.vmtk.org) to analyse the vessels and to help the user choose sensible parameters (e.g. grid resolution) through simplified models of the flow in the network and to place the extraction regions appropriately. This work would require good Python programming skills, good data handling and an understanding of how to create a GUI.

* HemeLB currently is single threaded but we are interested in exploring hybrid parallelism through the addition of OpenMP. The project would involve implementing hybrid parallelisation within the application, exploring the consequences of this and optimising the improved code. This would require strong C++ programming skills and a good knowledge of MPI and OpenMPI.