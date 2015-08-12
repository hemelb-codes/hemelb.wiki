<!-- Name: Summary -->
<!-- Version: 3 -->
<!-- Author: jamespjh -->
## Dependencies
* [Mercurial](/wiki/MercurialConventions/) for version control
* [wiki/CMake] as a build system
* [wiki/Fabric] for deployment
* [VMTK](/wiki/Vmtk/), the Vascular Modelling ToolKit, to aid in constructing the simulation domain
* [VTK](http://www.vtk.org) is used by the setuptool and some of the post-processing
* [Python](http://www.python.org) is our scripting language of choice. [Numpy](http://numpy.scipy.org/) is also required
* [zlib](http://www.zlib.net/) for file compression
* [TinyXML](http://tinyxml.sourceforge.net/) for configuration files
* [ParMETIS](http://glaros.dtc.umn.edu/gkhome/metis/parmetis/overview) for domain decomposition
* [CPPUnit](http://cppunit.sourceforge.net/) for unittests
* An [MPI](http://www.mpi-forum.org/) library with support for MPI-I/O

## Main Code

* [wiki/Decomposition] discussion of how domain decomposition works in HemeLB.

## Tools
* [wiki/Fabric] (source:deploy/)
* The "Tools" directory
 * [wiki/Analysis] (source:Tools/analysis/)
 * Estimates *TODO: write a wiki page about this and add link here* (source:Tools/estimates/)
 * hemeTools (source:Tools/hemeTools)
 * setuptool (source:Tools/setuptool/)
 * steering (source:Tools/steering/)
 * visclients (source:Tools/visim/)
 * visim (source:Tools/visim/)
* Scripts (source:Scripts/)