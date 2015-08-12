<!-- Name: Vmtk -->
<!-- Version: 1 -->
<!-- Author: rupert -->
*= VMTK - Vascular Modeling Toolkit =
Website: http://www.vmtk.org/
## Building from source with EPD
 1. Build and install ITK
  a. Download from http://www.itk.org/
  a. `tar -xzf InsightToolkit-3.20.1.tar.gz`
  a. `mkdir InsightToolkit-3.20.1-build`
  a. `cd InsightToolkit-3.20.1-build`
  a. `ccmake ../InsightToolkit-3.20.1`
  a. Make sure BUILD_SHARED_LIBS is ON. You are likely to want to set CMAKE_INSTALL_PREFIX to somewhere in your home directory.
  a. `make`
  a. `make install`
 1.  Build and install VMTK
  a. Download from http://www.vmtk.org/
  a. `tar -xzf vmtk-0.9.0.tar.gz`
  a. `mkdir vmtk-0.9.0-build`
  a. `cd vmtk-0.9.0-build`
  a. `ccmake ../vmtk-0.9.0`
  a. If you get an error about ITK_DIR, set it to `<CMAKE_INSTALL_PREFIX for ITK>/lib/InsightToolkit`
  a. You are likely to want to set CMAKE_INSTALL_PREFIX to somewhere in your home directory.
  a. `make`
  a. On Linux, if you get errors about X11 libraries not existing, edit `<EPDROOT>/lib/vtk-5.6/UseVTK.cmake` to correct the paths to the complained about libraries
  a. `make install`
 1. Set up environment variables
  a. Add the following to your `.bash_profile`
  a. On Linux:

    LD_LIBRARY_PATH=<VMTK CMAKE_INSTALL_PREFIX>/lib/vmtk:<ITK CMAKE_INSTALL_PREFIX>/lib/InsightToolkit:$LD_LIBRARY_PATH
    PYTHONPATH=<VMTK CMAKE_INSTALL_PREFIX>/lib/vmtk:$PYTHONPATH
  a. On OSX

    
    DYLD_LIBRARY_PATH=<VMTK CMAKE_INSTALL_PREFIX>/lib/vmtk:<ITK CMAKE_INSTALL_PREFIX>/lib/InsightToolkit:$DYLD_LIBRARY_PATH
    PYTHONPATH=<VMTK CMAKE_INSTALL_PREFIX>/lib/vmtk:$PYTHONPATH