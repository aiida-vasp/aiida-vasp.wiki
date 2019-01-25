This is a document that will try to coordinate the output node naming and content for the plane wave codes.

A note: We should not strive to put all ionic/displacement/trajectory dependent variables into TrajectoryData. Possibly one is only interested in one of those quantities and then it makes no sense to store everything in the database. TrajectoryData could be used as a composite, taking links to the other datatypes. E.g. if several steps is done and all the other datatypes (not just StructureData) changes, i.e. KpointData one can store links to these. In general we could do this for most quantities.

Quantities of interest (might not be in the respective parsers yet):
- The kpoint grid used
  - Grid used for regular calculations (this is already present as KpointsData).
  - Including possible changes of the irreducible grid due to atomic displacements etc. (often handles as ionic steps). This is currently not a possibility and several KpointsData has to be used. These can however not be be stored in any other AiiDA data object. The only option is now to store the kpoints in custom ArrayData objects.
  - Full k-point grids when special methods are used. E.g. we might want to store both the irreducible used for the regular calculation and another kpoint object for some special property. Now, these kpoints are stored in custom ArrayData objects, which contain both this kpoint grid and the quantities of interest. Again, there is a problem of not being able to store AiiDA data objects inside others.

- the structure