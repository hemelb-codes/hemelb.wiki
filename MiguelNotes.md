<!-- Name: MiguelNotes -->
<!-- Version: 19 -->
<!-- Author: miguel -->
Notes that sometimes come handy:
 * Getting KDiff3 to work properly with `hg merge` in MacOSX [here](http://mercurial.selenic.com/wiki/KDiff3)

 * Running the snapshot converter as a module

    env PYTHONPATH=/Users/mobernabeu/Documents/workspace/hemelb/Tools:$PYTHONPATH python -m hemeTools.converters.SnapshotUnstructuredGridReader ../../network_0_125mm.gmy snapshot_020000.dat

 * Having a quick look at the number of blocks/sites in a geometry

    env PYTHONPATH=/Users/mobernabeu/Documents/workspace/hemelb/Tools:$PYTHONPATH python /Users/mobernabeu/Documents/workspace/hemelb/Scripts/GmyParser.py config.gmy

 * NumPy for MATLAB users: [here](http://www.scipy.org/NumPy_for_Matlab_Users)

 * Animated solutions of Womersley flow: http://lions.math.hr/tok-kroz-cijev/tekstovi/womersley/womersley_en.html

 * Building with options remotely: 

    fab localhost sync configure_code_only:HEMELB_KERNEL=NNCY build_code_only install_code_only

 * Merging mercurial branches: http://stackoverflow.com/questions/2237222/how-to-correctly-close-a-feature-branch-in-mercurial

# Setup tool
 * Building the setup tool from `hemelb/Tools/setuptool`:

    python setup.py build_ext --inplace

 * Running the setup tool from `/Users/mobernabeu/Documents/workspace/hemelb/Tools/setuptool`

    env PYTHONPATH=$CWD:$PYTHONPATH scripts/hemelb-setup

 * In order to do a "make clean" of the setup tool you need to get rid of (relative to `hemelb/Tools/setuptool`)

    build/
    HemeLbSetupTool/Model/_Generation.so
    HemeLbSetupTool/Model/Generation.py 
    HemeLbSetupTool/Model/Generation/Wrap.cpp

# Chaste stuff
 * Checkout a user project: go into `trunk/projects` and `svn co https://chaste.cs.ox.ac.uk/svn/Chaste/projects/{ozzy,VascularRemodelling}`

# HECToR builds and runs

    fab hector15LbgkBflLadd sync code_only
    fab hector15LbgkBflLadd hemelb:config=Cylinder_Re1.0_D20_Axis29_Ioletvelocity,cores=64,wall_time="0:20:0"


    +hectorLRIruns:
    +  import: hector
    +  cmake_options:
    +    HEMELB_USE_ALL_WARNINGS_GNU: "OFF"
    +    CMAKE_CXX_COMPILER: "CC"
    +    CMAKE_C_COMPILER: "cc"
    +    CMAKE_CXX_FLAGS_RELEASE: ""
    +    HEMELB_OPTIMISATION: "-O3"
    +    HEMELB_DEPENDENCIES_SET_RPATH: "OFF"
    +    CTEMPLATE_PATCH_ALIGN: "ON"
    +    HEMELB_WALL_BOUNDARY: BFL
    +    HEMELB_KERNEL: NNCYMOUSE
    +    HEMELB_WALL_INLET_BOUNDARY: NASHZEROTHORDERPRESSUREBFL
    +    HEMELB_WALL_OUTLET_BOUNDARY: NASHZEROTHORDERPRESSUREBFL
    +  job_name_template: '${config}_${build_number}_${machine_name}_LRI_$cores'
    +  install_path_template: '$work_path/install/FabricHemelb_LRI'


    hector15LbgkSbb:
      import: hector
      cmake_options: 
        HEMELB_USE_ALL_WARNINGS_GNU: "OFF"
        CMAKE_CXX_COMPILER: "CC"
        CMAKE_C_COMPILER: "cc"
        CMAKE_CXX_FLAGS_RELEASE: ""
        HEMELB_OPTIMISATION: "-O3"
        HEMELB_DEPENDENCIES_SET_RPATH: "OFF"
        CTEMPLATE_PATCH_ALIGN: "ON"
        HEMELB_LATTICE: D3Q15
        HEMELB_WALL_BOUNDARY: SIMPLEBOUNCEBACK
        HEMELB_KERNEL: LBGK
      job_name_template: '${config}_${build_number}_${machine_name}_15_LBGK_SBB_$cores'
      install_path_template: '$work_path/install/FabricHemelb_15_LBGK_SBB'
    
    hector15LbgkBfl:
      import: hector
      cmake_options:
        HEMELB_USE_ALL_WARNINGS_GNU: "OFF"
        CMAKE_CXX_COMPILER: "CC"
        CMAKE_C_COMPILER: "cc"
        CMAKE_CXX_FLAGS_RELEASE: ""
        HEMELB_OPTIMISATION: "-O3"
        HEMELB_DEPENDENCIES_SET_RPATH: "OFF"
        CTEMPLATE_PATCH_ALIGN: "ON"
        HEMELB_LATTICE: D3Q15
        HEMELB_WALL_BOUNDARY: BFL
        HEMELB_KERNEL: LBGK
      job_name_template: '${config}_${build_number}_${machine_name}_15_LBGK_BFL_$cores'
      install_path_template: '$work_path/install/FabricHemelb_15_LBGK_BFL'
    
    hector15LbgkSbbLadd:
      import: hector
      cmake_options:
        HEMELB_USE_ALL_WARNINGS_GNU: "OFF"
        CMAKE_CXX_COMPILER: "CC"
        CMAKE_C_COMPILER: "cc"
        CMAKE_CXX_FLAGS_RELEASE: ""
        HEMELB_OPTIMISATION: "-O3"
        HEMELB_DEPENDENCIES_SET_RPATH: "OFF"
        CTEMPLATE_PATCH_ALIGN: "ON"
        HEMELB_LATTICE: D3Q15
        HEMELB_KERNEL: LBGK
        HEMELB_IOLET_BOUNDARY: LADDIOLET
        HEMELB_WALL_IOLET_BOUNDARY: LADDIOLETSBB
      job_name_template: '${config}_${build_number}_${machine_name}_15_LBGK_SBB_LADD_$cores'
      install_path_template: '$work_path/install/FabricHemelb_15_LBGK_SBB_LADD'
    
    hector15LbgkBflLadd:
      import: hector
      cmake_options:
        HEMELB_USE_ALL_WARNINGS_GNU: "OFF"
        CMAKE_CXX_COMPILER: "CC"
        CMAKE_C_COMPILER: "cc"
        CMAKE_CXX_FLAGS_RELEASE: ""
        HEMELB_OPTIMISATION: "-O3"
        HEMELB_DEPENDENCIES_SET_RPATH: "OFF"
        CTEMPLATE_PATCH_ALIGN: "ON"
        HEMELB_LATTICE: D3Q15
        HEMELB_WALL_BOUNDARY: BFL
        HEMELB_KERNEL: LBGK
        HEMELB_IOLET_BOUNDARY: LADDIOLET
        HEMELB_WALL_IOLET_BOUNDARY: LADDIOLETBFL
      job_name_template: '${config}_${build_number}_${machine_name}_15_LBGK_BFL_LADD_$cores'
      install_path_template: '$work_path/install/FabricHemelb_15_LBGK_BFL_LADD'
    
    hector19LbgkSbb:
      import: hector
      cmake_options: 
        HEMELB_USE_ALL_WARNINGS_GNU: "OFF"
        CMAKE_CXX_COMPILER: "CC"
        CMAKE_C_COMPILER: "cc"
        CMAKE_CXX_FLAGS_RELEASE: ""
        HEMELB_OPTIMISATION: "-O3"
        HEMELB_DEPENDENCIES_SET_RPATH: "OFF"
        CTEMPLATE_PATCH_ALIGN: "ON"
        HEMELB_LATTICE: D3Q19
        HEMELB_WALL_BOUNDARY: SIMPLEBOUNCEBACK
        HEMELB_KERNEL: LBGK
      job_name_template: '${config}_${build_number}_${machine_name}_19_LBGK_SBB_$cores'
      install_path_template: '$work_path/install/FabricHemelb_19_LBGK_SBB'
    
    hector19LbgkBfl:
      import: hector
      cmake_options: 
        HEMELB_USE_ALL_WARNINGS_GNU: "OFF"
        CMAKE_CXX_COMPILER: "CC"
        CMAKE_C_COMPILER: "cc"
        CMAKE_CXX_FLAGS_RELEASE: ""
        HEMELB_OPTIMISATION: "-O3"
        HEMELB_DEPENDENCIES_SET_RPATH: "OFF"
        CTEMPLATE_PATCH_ALIGN: "ON"
        HEMELB_LATTICE: D3Q19
        HEMELB_WALL_BOUNDARY: BFL
        HEMELB_KERNEL: LBGK
      job_name_template: '${config}_${build_number}_${machine_name}_19_LBGK_BFL_$cores'
      install_path_template: '$work_path/install/FabricHemelb_19_LBGK_BFL'


# Regular mesh formats

 * OpenQVis: Actually two files, one with metadata, other raw
 * Field3D: HDF5 format, has c++ library.
 *  binvox: RLE'd raw + metadata
 *  NiftI: neuro-imaging format
 *  Blender: does not seem well documented though
 * VTK's vtkMultiBlockDataSet

# Python notes

    import quantities as pq
    assert isinstance(q, pq.Quantity)