<!-- Name: HomeBrew -->
<!-- Version: 4 -->
<!-- Author: jamespjh -->
## HemeLB and HomeBrew

HemeLB has some dependencies which can be tricky to install from source on some versions of OSX.

But it works nicely if these are installed via homebrew.

Get Homebrew, from http://mxcl.github.com/homebrew/

Then:

> brew tap homebrew/dupes

Then:

> brew install ctemplate open-mpi boost	parmetis cmake vtk zlib cppunit metis

Then:

> sudo easy_install pip

> sudo pip install cython yaml wxpython fabric 

And you should be good to go.

Currently, there's a version mismatch between the boost hemelb expects and the one installed by brew, but they're compatible.

Make this change to dependencies/CMakeLists.txt in the boost section:

>        find_package(Boost 1.53 COMPONENTS ${BOOST_LIBS})

>        if (Boost_INCLUDE_DIR)
