h2. Velocity Output Boundary Conditions 


This refers to boundary conditions which must output some property of the sites which neighbour them, for multiscale simulations.

There are a few problems:

1. Iolet must be aware of sites which neighbour it.
2. Iolet must be able to run a property extraction across those sites.
3. Neighbouring sites may be on different processors.

h2. Awareness of neighbouring sites 


The Iolet can have a list of the site ids, set-up during  initialisation (`[[BoundaryValues]]::BoundaryValues`)

h2. Property extraction on sites neighbouring Iolet 


Iolet is or has a new !Iterable[[DataSource]] subclass, a !Site[[ListIterableDataSource]].

h2. Iolets which cross cores 


Here, we must use the same solution as in [[NeighbourAware]]BCs. Iolets, like BCs, must yield a !Required[[FieldInformation]] for their neighbouring sites, so that the !Neighbouring[[DataManager]] can ensure the info is loaded. The !Site[[ListIterableDataSource]] needs to check both for local and !Neighbouring[[DataManager]] sites.

Go for this design, but note that a better alternative would be to reduce the data on each task before sending to the iolet's master core and summing there. Note in code and create (unscheduled) ticket