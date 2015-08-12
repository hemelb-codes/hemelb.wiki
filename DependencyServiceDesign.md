<!-- Name: DependencyServiceDesign -->
<!-- Version: 4 -->
<!-- Author: jamespjh -->
## Design for the dependency service

A local, custom set of lightweight scripts to achieve some of the functionality of maven.

### Server side

#### Mercurial repositories

* hemelb-engine - the principle C++ repository
* hemelb-tools - the python scripting tools - I'm proposing we move these into a separate repository
* hemelb-clients - the java visualisation clients
* hemelb-input - the diffTest and other regression tests
* hemelb-system - repository for the master build script, dependency manager, and fabric files
* parmetis
* tinyxml
* cppunit

### Client side

#### Build site layout

* hemelb_root
  * hemelb-engine
    * For now, as current, using make to build, eventually, should be tidied up and use Scons.
  * hemelb-input
  * hemelb-system
  * hemelb-tools
  * hemelb-clients
  * dependencies
    * parmetis
    * tinyxml
    * cppunit
  * bin
    * symlinks to executables as appropriate
  * run - space where input/output files get put when you're running, see [separate design](/wiki:RunSpacesDesign/) to be written.

Procedure for a local build:

    mkdir hemelb
    hg clone ssh://hg@entropy.chem.ucl.ac.uk/hemelb-system
    hemelb-system/prepare

Invoking 'prepare' in hemelb-system will clone the other mercurial repositories, and build each. (Can use arguments to just get some components.) It will set up a symlink from hemelb/.fabfile to hemelb/hemelb-system/.fabfile so fabric can be invoked anywhere.

Procedure for a remote build:

    cd hemelb
    fab legion prepare
This will invoke the prepare script at the user's $home/hemelb on legion.

hemelb-prepare will contain a file specifying *tags* of each repository to check out. These tags correspond to three-digit version numbers of each element.
Each repository will contain, at it's root, a Requirements file specifying the version numbers of other components it needs.
e.g. hemelb-input/Requirements:


       hemelb ~> 0.2
       hemelb-tools ~> 0.4

Btw, this is a standard versioning algebra, ~>0.2 means anything from 0.2.0 to 0.2.infinity is OK, whereas >0.2 means anything from 0.2.0 to the infinite future, and =0.2 means 0.2.0 exactly.

### Hywel's comments
 * hemelb-input should really be hemelb-tests since we're going to start storing actual input files for runs on /store* [JH: Agreed]
 * I think the default should be for `prepare` to only retrieve the main code, and for additional arguments to select extra components (rather than the default being to get all components) [JH: OK]

### Additional thoughts by James
 * Where should the eclipse project(s) go?
 * Appropriate environment variables should be exported by a -system script for the hemelb make tool to find header files and libraries from the dependencies. 
