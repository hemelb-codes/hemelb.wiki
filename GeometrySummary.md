<!-- Name: GeometrySummary -->
<!-- Version: 4 -->
<!-- Author: jamespjh -->
## Describes the new brief summary file for geometries

This will be a yaml formatted file, with a type field as the first field indicating the geometry type.
Which quantities are then given is dependent upon the type, but *MUST* be sufficient to know everything about the geometry, given the type.
That is, there should be a mapping from the type to a piecewise equation for the locus of the idealised bounding surface.
Resolution must be some reflection of how the polygon-based description deviates from the idealised geometry. It's interpretation is geometry-dependent.


    type: <string>
    resolution: <double>
    [... type specific information]

Type specific information for a cylinder:

    ends:
      - [<double>,<double>,<double>]
      - [<double>,<double>,<double>]
    radius: <double>
For a cylinder, resolution is an integer, giving the number of segments around the circumference

Similar type specific information will be defined for other geometries.
