<!-- Name: PropertyExtraction -->
<!-- Version: 8 -->
<!-- Author: hywel -->
# Property Extraction Design

## Overview

This page is for outlining and discussing the design of a HemeLB feature that will allow for trivial extraction of flow properties (pressure, velocity, stress) from specified parts of the geometry (planar section, line segment, whole geometry) either while the simulation is in progress (with a fixed period, in iterations) or as a post-processing step. Extraction is to an output file in a single format.

?? Use CTemplate for doing the output ??

?? Can it work without having the whole dataset in memory (i.e. can we run over one element at a time ??

?? How well does it work in parallel ??

?? XDR or HDF5 would be better for parallel writing but XML / BSON / CSV are easier to work with for data input ??

## Components

This work is anticipated to require the following components:
 * A .dat snapshot parser in C++
 * Additions to config.xml (and the reader) to define output properties
 * An extra layer in the C++ code that computes macroscopic properties from the lattice data and caches them.
 * An IteratedActor for doing things with the properties.
 * A class that has a set of output property requirements which can take some kind of `IterableDataSource` and works out what to output.
 * 2 data source implementations - the snapshot file parser and the "macroscopic property layer" described above.
 * 3 implementations of a property request, for planes, lines and the whole geometry.

## How they fit together

To extract data during the simulation, the `PropertyActor` is called every iteration. It cycles through each output it has been requested to make (each `PropertyRequest`) and determines if it should create output for this iteration.

If it should output, it passes the `MacroscopicProperty` object to the `PropertyOutputter` class along with the `PropertyRequest`.
 * The `MacroscopicProperty` class has a `LatticeData` object and a cache of computed densities, velocities and stresses and a list of the iteration on which each was most recently computed. This class will be filled in by the LB core and accessed by the visualisation components, snapshot writer, `PropertyOutputter` and anything else that uses macroscopic properties. It will let us fully separate the LB and VIS bits of HemeLB.
 * The `MacroscopicProperty` class will derive from the `IterableDataSource`, implementing functions for iterating over each site and getting its location, density, velocity etc.
 * The `PropertyOutputter` iterates over each site in the `IterableDataSource` it has been passed, determining whether that site is relevant to the `PropertyRequest` and outputting it if relevant. This will be done in parallel - each `PropertyRequest` will, when initialised, determine the offset into the file to write at for the core it lives on.

To extract data as a post-processing step, the `SnapshotParser` will be used as the `IterableDataSource` for the `PropertyOutputter`.

Each `PropertyRequest` will do clever precomputation on initialisation to work out offsets into the file and, therefore, the number of local sites that relate to the request. One of its functions will be to take a site id and return a boolean signifying whether that site is to be included in the output. This is trivial for the `GeometryWidePropertyRequest`, the `LineSegmentPropertyRequest` will take two endpoints and the `PlanarPropertyRequest` will take a point on the plane and a normal vector. Each of the last two will return true for any site within 0.5 lattice units of the line / plane.

## To be decided

Data file format. Needs to be good for reading into graphs but also needs to be parallel friendly.

Post-processing interface. This could be wrapped in Python to make it scriptable. Or we could have a separate executable that is passed a xml file with only the `properties` element, and the location of the snapshots.

## Sample config.xml

    <hemelbsettings>
      <simulation .... />
      <properties>
        <propertyoutput frequency="100" file="wholegeometryvelocityandstress.dat">
          <wholegeometry>
            <field type="velocity" name="Whole velocity field"/>
            <field type="vonmisesstress"/>
          </wholegeometry>      
        </propertyoutput>
        <propertyoutput frequency="100" file="centrelinepressure.dat">
          <linegeometry>
            <point x="0" y="0" z="0"/>
            <point x="0" y="0" z="1000"/> 
            <field type="pressure"/>
          </linegeometry>    
        </propertyoutput>
      </properties>
      Rest of file...
    </hemelbsettings>

## Sample output

This would be for the first case described in the above xml, i.e. the wholegeometryvelocityandstress.dat file.

The whole of the following would be XDR-encoded.


    2                         //Field count
    "Whole velocity field"    // Fields description
    "vonmisesstress"          // Fields description
    3                         // Field entry length in numbers of floats
    1                         // Field entry length in numbers of floats
    403                       // Number of sites output per iteration
    0                         // Iteration number
    0 1 1 3.4 2.3 1.9 1.3             // site x, y and z, velocity for that site, von Mises stress for the site.
    0 1 2 3.6 1.1 -0.4 1.2             // site x, y and z, velocity for that site, von Mises stress for the site.
    401 more of those...
    100                       // Iteration number
    0 1 1 3.43 -1 -4 1.33           // site x, y and z, velocity for that site, von Mises stress for the site.
    0 1 2 3.5 0 0.2 1.25            // site x, y and z, velocity for that site, von Mises stress for the site.
    401 more of those...

## Planned future extensions
 * Pointlist geometry type
 * Cube geometry type
 * Site type list (e.g. inlet, inlet+wall, outlet) as an orthogonal way of specifying geometry type
 * Reductions on fields over the iteration (fieldmax, fieldmin, fieldmean, fieldsum, pointmax, pointmin, pointmean, pointsum) that are output in a human-readable format (written from a single core at the end, like the other reports). These are over a set geometry type, averaged over the simulation. They can either be averaged over the geometry type (a single value output) or unaveraged, output for each site in the geometry type.