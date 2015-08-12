I can Google common errors, but will put some uncommon ones here:

Solving the "ISO C++ forbids declaration of with no type" error: 
- Apparently this happens commonly when there are somehow circular includes as well as include guards. It's most easily fixed by checking the source files you're working on for unnecessary includes, and removing these.

h2. Overall structure for the Multiscale code: 


Intercommunicand classes:
* An "intercommunicand" is an object which has values which must be shared with other processes in a multiscale simulation.

Intercommunicator classes:
* Abstract representation of an intercommunicator capable of communicating between processes.

[[InOutlet]] classes:
* An inlet/outlet whose density is obtained from some other source (e.g., the multiscale intercommunicator or some static function). 

[[VelocityAware]] [[InOutlets]]:
* These are multiscale Iolets which also calculate velocities at the boundaries.
* VA iolets contain a [[NeighbouringDataManager]] (NDM), which is used to obtain the relevant site information at the boundary.
* VA iolets also contain an [[ArbitrarySiteListIterableDataSource]], which contains the list of sites on the boundary.

h2. TODOs 


* Inverted Boundary list in MSMaster is still a dummy.
* Put in [[ConvertToPhysicalUnits]] in the [[PropertyCache]] in the VAiolet.

h2. Debug Notes 


If the multiscale causes a hang in the Coalesced Communication Phase, do a double-breakpoint check to fix it in the unit tests:
break [[SimulationMaster]].h:38
run
break [[StoringNet]].cc:28
continue

h3. Circular dependencies 


The circular dependencies usually lead to non-intuitive errors like:
<pre><code>
[ 36%] Building CXX object lb/C[[MakeFiles]]/hemelb_lb.dir/Macroscopic[[PropertyCache]].cc.o
In file included from /home/derek/Codes/hemelb-dev/hemelb/Code/lb/boundaries/iolets/In[[OutLets]].h:18,                                                                                                                                          
                 from /home/derek/Codes/hemelb-dev/hemelb/Code/configuration/SimConfig.h:16,
                 from /home/derek/Codes/hemelb-dev/hemelb/Code/geometry/LatticeData.h:18,
                 from /home/derek/Codes/hemelb-dev/hemelb/Code/lb/Macroscopic[[PropertyCache]].h:14,
                 from /home/derek/Codes/hemelb-dev/hemelb/Code/lb/Macroscopic[[PropertyCache]].cc:10:
/home/derek/Codes/hemelb-dev/hemelb/Code/lb/boundaries/iolets/In[[OutLetVelocityAware]].h:55: error: ‘hemelb::lb::[[MacroscopicPropertyCache]]’ has not been declared
/home/derek/Codes/hemelb-dev/hemelb/Code/lb/boundaries/iolets/In[[OutLetVelocityAware]].h:74: error: ISO C++ forbids declaration of ‘[[MacroscopicPropertyCache]]’ with no type
/home/derek/Codes/hemelb-dev/hemelb/Code/lb/boundaries/iolets/In[[OutLetVelocityAware]].h:74: error: invalid use of ‘::’
/home/derek/Codes/hemelb-dev/hemelb/Code/lb/boundaries/iolets/In[[OutLetVelocityAware]].h:74: error: expected ‘;’ before ‘*’ token
/home/derek/Codes/hemelb-dev/hemelb/Code/lb/boundaries/iolets/In[[OutLetVelocityAware]].h: In constructor ‘hemelb::lb::boundaries::iolets::[[InOutLetVelocityAware]]::[[InOutLetVelocityAware]]()’:
/home/derek/Codes/hemelb-dev/hemelb/Code/lb/boundaries/iolets/In[[OutLetVelocityAware]].h:40: error: class ‘hemelb::lb::boundaries::iolets::[[InOutLetVelocityAware]]’ does not have any field named ‘propertyCache’
/home/derek/Codes/hemelb-dev/hemelb/Code/lb/boundaries/iolets/In[[OutLetVelocityAware]].h: In copy constructor ‘hemelb::lb::boundaries::iolets::[[InOutLetVelocityAware]]::[[InOutLetVelocityAware]](const hemelb::lb::boundaries::iolets::[[InOutLetVelocityAware]]&)’:
/home/derek/Codes/hemelb-dev/hemelb/Code/lb/boundaries/iolets/In[[OutLetVelocityAware]].h:48: error: class ‘hemelb::lb::boundaries::iolets::[[InOutLetVelocityAware]]’ does not have any field named ‘propertyCache’
/home/derek/Codes/hemelb-dev/hemelb/Code/lb/boundaries/iolets/In[[OutLetVelocityAware]].h:48: error: ‘const class hemelb::lb::boundaries::iolets::[[InOutLetVelocityAware]]’ has no member named ‘propertyCache’
/home/derek/Codes/hemelb-dev/hemelb/Code/constants.h: At global scope:
/home/derek/Codes/hemelb-dev/hemelb/Code/constants.h:50: warning: ‘hemelb::NO_VALUE’ defined but not used
make[[2]: | *** [lb/C[[MakeFiles]]/hemelb_lb.dir/Macroscopic[[PropertyCache]].cc.o]] Error 1
make[[1]: | *** [lb/C[[MakeFiles]]/hemelb_lb.dir/all]] Error 2
make: *** [all] Error 2
</code></pre>

This means for example that the current class is trying to use a second class, which contains the current class as part of it.
The way to resolve this is to introduce a forward declaration and remove the include in the .h file. In this case I did:
<pre><code>
namespace hemelb
{
  namespace lb
  {
    class [[MacroscopicPropertyCache]];
</code></pre>


h2. Installation issues 

* <code>#error "SEEK_SET is #defined but must not be for the C++ binding of MPI"</code>
* Solved by adding -DMPICH_IGNORE_CXX_SEEK to the HemeLB Optimization flags.

* PGI-specific error:
<pre><code>
[  1%] Building CXX object log/C[[MakeFiles]]/hemelb_log.dir/LoggerCommon.cc.o                                                                                                                                                                   
In file included from /opt/apps/pgi7_2/mvapich2/1.2/include/mpi.h:1154,                                                                                                                                                                      
                 from /share/home/01578/dgroen/hemelb/hemelb/build/hemelb-prefix/src/hemelb/mpiInclude.h:4,
                 from /share/home/01578/dgroen/hemelb/hemelb/build/hemelb-prefix/src/hemelb/log/LoggerCommon.cc:5:
/opt/apps/pgi7_2/mvapich2/1.2/include/mpicxx.h:55:19: operator '>=' has no right operand
</code></pre>
* Resolved by not using gcc, but e.g., pgcc instead.

* PGI specific error: does not accept the -WAll compilation flag.
* Disable HEMELB_USE_ALL_WARNINGS_GNU

h2. SuperMUC build script 

<pre><code>
module load cmake
module load mercurial
module load parmetis
mkdir build && cd build
# ccmake ..
# CMAKE_CXX_COMPILER
# CMAKE_C_COMPILER
# configure!
# CPPUNIT_INCLUDE_DIR
# CPPUNIT_LIBRARY
# CTEMPLATE_INCLUDE_DIR
# CTEMPLATE_LIBRARIES
# METIS_LIBRARY
# PARMETIS_INCLUDE_DIR
# PARMETIS_LIBRARY
# TINYXML_INCLUDE_DIR
# TINYXML_LIBRARIES
# HEMELB_OPTIMISATION
cmake -D CMAKE_CXX_COMPILER=`which mpiCC` -D CMAKE_C_COMPILER=`which mpicc` ..
cmake -D METIS_LIBRARY=$PARMETIS_LIBDIR/libmetis.a -D PARMETIS_LIBRARY=$PARMETIS_LIBDIR/libparmetis.a -D PARMETIS_INCLUDE_DIR=$PARMETIS_BASE/include ..
cmake -D CTEMPLATE_INCLUDE_DIR=$WORK/include/ctemplate -D CTEMPLATE_LIBRARIES=$WORK/lib/libctemplate.so ..
cmake -D CPPUNIT_INCLUDE_DIR=$WORK/include/cppunit -D CPPUNIT_LIBRARY=$WORK/lib/libcppunit.so ..
cmake -D HEMELB_USE_STREAKLINES=OFF
cmake -D HEMELB_OPTIMISATION='-ipo -O3 -no-prec-div -xHost' ..

make -j 8
sed -ire 's/\/usr\/bin\/ar/xiar/' */C[[MakeFiles]]/hemelb_*.dir/link.txt
rm */libhemelb_*.a
rm hemelb 
make
</code></pre>

h2. Mercurial guides 


http://humblecoder.co.uk/blog/2010/02/24/working-with-named-branches-in-mercurial/