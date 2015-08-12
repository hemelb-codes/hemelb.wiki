<!-- Name: SetupToolRelease -->
<!-- Version: 6 -->
<!-- Author: jamespjh -->
This wiki page is to record stuff related with the release of the HemeLB setup tool as a separate software package in collaboration with RSDT.

## People to be e-mailed for requests of interest and requirements
 * Dr. Jörg Bernsdorf (German Research School for Simulation Sciences, Aachen, Germany), j.bernsdorf@grs-sim.de
 * Dr. Jonas Latt (FlowKit, Lausanne, Switzerland), jonas.latt@flowkit.com

## Draft e-mail

Dear <name>,

I am e-mailing you on behalf of the researchers behind the HemeLB fluid solver at the Centre for Computational Science, University College London (UCL). HemeLB is a lattice Boltzmann (LB) parallel solver for single phase fluids in sparse domains. To date, HemeLB has been applied to the simulation of blood flow in cerebral and retinal vasculatures.

As part of our software pipeline, we have developed a standalone Python tool for LB-compatible voxelisation of arbitrary domains. The tool input is a triangulation of the domain surface (defined in any VTK-compatible format). The user is allowed to specify the subdomain to be voxelised via the definition of flow inlets and outlets. The resulting subdomain is voxelised preserving the relevant neighbourhood information required by the LB algorithm including extra information on fluid sites next to a boundary (cut distances to walls, inlet/outlet identifiers etc.). The voxelisation is performed and stored in a sparse manner in order to minimise the number of non-fluid sites to be dealt with. GUI and command line versions of the tool are available.

We believe that this preprocessing step is fundamental in order to allow various LB codes to tackle problems of increasing complexity. In collaboration with UCL's Research Software Development Team (http://www.ucl.ac.uk/isd/staff/research_services/rsdt), we are considering releasing HemeLB's setup tool as a separate software package in order to maximise visibility and uptake. We also understand that in order to enable interoperability with other LB codes, standarised file formats and APIs must be stablished.

At this stage, we are seeking expressions of interest in the project. We plan to gather requirements on the standards to be defined at a later stage. 

Please do not hesitate to contact us should you have any question.

Best wishes,

<your name> and the HemeLB team
