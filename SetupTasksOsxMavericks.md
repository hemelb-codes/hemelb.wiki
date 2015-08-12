= HemeLB setup on OS X Mavericks=

It's probably easiest to first install Homebrew and then Canopy.
h2. General 

h3. Homebrew 

Go to http://brew.sh and follow the instructions.

h3. Canopy 

You want the Academic, 64 bit version. Go to
https://enthought.com/products/canopy/academic/
and register with an academic email address. Then download the installer.

Note that you may prefer to do a system-wide install rather than in your home directory only. See:
http://docs.enthought.com/canopy/configure/canopy-cli.html

h3. Mercurial 

Not included in OS X by default.
<pre><code>
brew install mercurial
</code></pre>

h3. CMake 

See [CMake] for details.
<pre><code>
brew install cmake
</code></pre>

h2. Tools 

If using Canopy, ensure that you use the Canopy package manager to install quantities.

h2. Setup Tool 


h3. CGAL 

Install via homebrew
<pre><code>
brew install cgal
</code></pre>

h3. Install VMTK 

You may be able to build it yourself as in the [[wiki:[[SetupTasks]]#VMTK | generic notes] and [wiki:[[SetupTasksOsxMountainLion]]#InstallVMTK the Mountain Lion notes]].

For VMTK 1.2, you can use the binary egg as follows:
1. Set up a new virtual environment and activate it
<pre><code>
SETUPTOOL_ROOT=~/sw/setuptool
/Applications/Canopy.app/Contents/MacOS/Canopy_cli venv -s $SETUPTOOL_ROOT
source $SETUPTOOL_ROOT/bin/activate
</code></pre>
1. Install necessary packages
<pre><code>
enpkg wxPython readline swig Cython
</code></pre>
1. Download the binary egg from http://www.vmtk.org/download/ and install it with
<pre><code>
easy_install ~/Downloads/vmtk-1.2-py2.7-macosx-10.9-intel.egg
</code></pre>
1. Find the package directory with
<pre><code>
python -c 'import pkg_resources; print pkg_resources.get_distribution("vmtk").location'
</code></pre>
1. Edit the venv activate script to set VMTK environment variables. Add at the end
<pre><code>
# VMTK
export VMTKHOME=<path from above>
export PATH=$VMTKHOME/vmtk/bin:$PATH
export DYLD_LIBRARY_PATH=$VMTKHOME/vmtk/lib:$DYLD_LIBRARY_PATH
export PYTHONPATH=$VMTKHOME/vmtk/lib:$VMTKHOME/vmtk:$PYTHONPATH
</code></pre>
1. Deactivate and reactivate the venv.
1. We now need to fix the linking, because it's wrong.
 a. Figure out old, wrong python library path:
<pre><code>
cd $VMTKHOME/vmtk/lib
otool -L vtk[[CommonPython]].so
</code></pre>
 Now look for the line that links to the system python framework. Store in a variable. For me this is
<pre><code>
old_py=/System/Library/Frameworks/Python.framework/Versions/2.7/Python
</code></pre>
 a. Figure out the new library.
<pre><code>
otool -L `which python`
</code></pre>
 Find the python library, usually ending either "Python" or "libpython<optional version number>.dylib". For me this was
<pre><code>
new_py=@rpath/Python
</code></pre>
 a. Change the linking of all the VMTK and VTK libraries. Don't worry - if the old path isn't in the library, `install_name_tool` won't do anything.
<pre><code>
cd $VMTKHOME/vmtk/lib
for lib in *; do install_name_tool -change $old_py $new_py $lib; done
</code></pre>
1. Check it works!
 a. VTK and WX:
<pre><code>
cd ~
python -m vtk.wx.wxVTK[[RenderWindowInteractor]]
</code></pre>
 This should pop up a window with a cone in it, that you can turn around. Exit with 'q'
 b. VMTK
<pre><code>
cd $HEMELB/../RegressionTests/diffTest
gunzip -k cyl.stl.gz
vmtksurfaceviewer -ifile cyl.stl
</code></pre>
 This should open a window with a cylinder in it. Exit with 'q'.

h3. Setuptool 

See the [[wiki:[[SetupTasks]]#[[SetupTool]] | generic instructions]]

h2. HemeLB 


h3. Install MPI 

OS X no longer comes with an MPI
<pre><code>
brew install open-mpi
</code></pre>


h3. Optional dependencies 

The HemeLB master CMake file is able to install these but it may be
easier to use `brew`.

<pre><code>
brew install ctemplate
brew install cppunit
brew install tinyxml
brew install boost
</code></pre>

If you want to install ParMETIS this way, then you must "tap" the
science Homebrew repo first, if you haven't already:
<pre><code>
brew tap homebrew/science
brew install parmetis
</code></pre>
