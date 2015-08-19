<!-- Name: CMake -->
<!-- Version: 3 -->
<!-- Author: jamespjh -->
## CMake

_**Note:** This information may be outdated. Cf. issue [#552](../../issues/552)._

HemeLB uses [CMake](http://www.cmake.org/) to build and install it's C and C++ dependencies, and the main HemeLB executable.

CMake works best with 'out of source' builds, these are recommended for HemeLB. 
These involve creating a 'build' directory, then running CMake to configure a build which will place object files in that directory. 
The source tree remains uncluttered.

To build and install from any CMake file (CMakeLists.txt) do:

         > mkdir build
         > cd build
         > cmake <path to directory containing CMakeLists.txt> <options>
         > make
         > make install (optional, will copy executables into path.)

Common options include -DCMAKE_INSTALL_PREFIX to set the path to install to, if you do not have root.

CMake options can be configured with a GUI on many systems by using ccmake instead of cmake above.
     * When the ccmake gui appears:
     * press c to generate options, press e to move on from any messages displayed by cmake. 
     * edit any options displayed, 
     * press c to see if there are any new options resulting from the previous round of choices
     * repeat until you are happy with the options
     * press g to generate the build
     * move on to the make step as usual.

### CMake build types with HemeLB

HemeLB provides three entry points to the CMake system. 
     * When building for use, the "Master build file" is easiest to use
     * When building for development, the individual "Code" and "dependencies" entry points provide the most control.

* Code build file
     * Resides in Code/ directory
     * Assumes all HemeLB dependencies are installed and accessible
     * Builds HemeLB and optionally the unit-tests

* Dependencies build file
     * Resides in dependencies/ directory
     * Builds dependencies for HemeLB and places them where the Code/ build will find them
     * Attempts to download from the internet
     * Will look for pre-downloaded tarballs of dependencies in dependencies/distributions (or choose where with ccmake)

* Master build file
     * Resides at the top level of the HemeLB checkout
     * Optionally builds all HemeLB components
     * Will download and build HemeLB dependencies as necessary
     * Invokes Code and Dependencies builds.

### Useful CMAKE options.

Many configuration options can be set to influence the cmake build. These can be set with -D<OPTION>=<VALUE> or using the ccmake gui. Documentation for these options appears in CCMake.

Some of the more commonly changed ones are listed here:

Global options:
* CMAKE_BUILD_TYPE: Can be None, Debug or Release. Release compiles with optimisation. Debug compiles with -g.
* TIXML_USE_STL: Should TinyXML use the C++ Standard template library?

Options for Code, or master build:
* CMAKE_INSTALL_PREFIX: Location where make install will install to.
* (CPPUNIT;PARMETIS;TINYXML)-(LIBRARY;INCLUDE): Locations where dependent libraries will be obtained
* USE_HEMELB_DEBUGGER: When HemeLB runs, should automatically start and attach to a system-appropriate debugger.
* USE_MULTIMACHINE: Use support for multi-level parallelism.
* HEMELB_BUILD_UNITTESTS: Should the unit-tests be built?
* HEMELB_LOG_LEVEL: Log level, can be debug, info, or warning.
* HEMELB_STEERING_LIB: Library for HemeLB steering, can be basic or none.
        
Options for dependencies, or master build:
* CPPUNIT_TARBALL, TINYXML_TARBALL, PARMETIS_TARBALL: URL to download or path to find dependency tarchive. (If cmake detects a local install of these, the TARBALL options will not be enabled.)