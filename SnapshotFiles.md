This page describe the format of HemeLB snapshot files, used to create regular records of the state of each fluid site in a simulation.

These files should have the extension ".dat".

h2. Overview of the format 


The file is entirely encoded using XDR. It begins with a header section describing global characteristics of the geometry being simulated. Following this, data is given about individual fluid sites. Each fluid site occupies the same number of bytes in the file, including the 3D coordinates of the point being described.

This page refers multiple times to the "containing cube" of the sites simulated. This refers to a lattice-aligned minimal cube that completely contains the geometry being simulated. We also use the terms "fluid site" and "voxel" interchangeably.

No ordering of the fluid sites is guaranteed. It is not guaranteed that each fluid site in the containing cube will be described in the fluid site section (some of the sites within the containing cube will be solid; these are omitted from the file).

h2. Detailed description of the format 


Here we describe in detail each section of the snapshot file format.

h3. The header section 


The header section is at least 16 bytes long.

The first 4 bytes are an unsigned int equal to the HemeLB magic number (0x686c6221)
The next 4 bytes are an unsigned int equal to the Snapshot magic number (0x736e7004)
The next 4 bytes are an unsigned int equal to the current snapshot version number (currently 2)
The next 4 bytes are an unsigned int equal to the total length in bytes of the header section (//including these first 16 bytes//). In version 2, this length is 80 bytes.

Version 2 then continues with the following (in 64 bytes, giving the total of 80, above):
* An int describing the stability state of the simulation. 0 Stable
* A double equal to the "voxel size". This is the real-world length of one lattice unit.
* 3 doubles for the real-world x, y and z components of the (0,0,0) lattice site.
* 3 ints for the lattice coordinates of the lower-near-left corner of the containing cube.
* 3 ints for the lattice coordinates of the upper-far-right corner of the containing cube.
* 1 int for the total number of fluid sites in the geometry.

These are designed to be sufficient for useful calculations about the file and the geometry:
* The real-world coordinates of the containing cube are found by vector calculation: 
<code>origin + (voxelsize) * (lower-near-left)</code> and <code>origin + (voxelsize) * (upper-far-right)</code>
* The length of the rest of the file will be proportional to the number of fluid sites in the geometry
* The real-world coordinates of a given lattice site at <code>(x,y,z)</code> in absolute lattice coordinates is given by: 
<code>(origin_x + voxelsize * x, origin_y + voxelsize * y, origin_z + voxelsize * z)</code>

h3. The fluid site section 


Each fluid site has a contiguous 32-byte section in the file.

This section contains:
* 3 ints for the //relative// lattice site coordinates of the site
* 1 float for the fluid pressure at the site
* 3 floats for the fluid velocity at the site
* 1 float for the fluid stress at the site

The pressure, velocity and stress are in real-world units (mmHg, m/s and Pa respecitvely). The type of stress given will depend on the configuration for the simulation. It will either be shear stress or von Mises stress. In the case of shear stress, sites away from walls will have a negative value.

Note that the lattice coordinates given are relative to the lattice coordinates of the lower-near-left corner of the containing cube. The absolute lattice coordinates are given by:

<code>(relative_x + lower-near-left_x, relative_y + lower-near-left_y, relative_z + lower-near-left_z)</code>.

Hence to get real-world coordinates from relative lattice coordinates:
<code>(origin_x + voxelsize * (relative_x + lower-near-left_x), ...)</code>