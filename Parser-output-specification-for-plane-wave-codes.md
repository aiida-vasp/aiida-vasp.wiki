This is a document that will try to coordinate the output node naming and content for the plane wave codes.

A note: We should not strive to put all ionic/displacement/trajectory dependent variables into TrajectoryData. Possibly one is only interested in one of those quantities and then it makes no sense to store everything in the database. TrajectoryData could be used as a composite, taking links to the other datatypes. E.g. if several steps is done and the KpointData changes between each step, one could imagine storing several links to the regular KpointData

Quantities of interest (might not be in the respective parsers yet):
- the kpoint grid used
  - grid used for regular calculations (this is already present as KpointsData).
  - including possible changes of the irreducible grid due to atomic displacements etc. (often handles as ionic steps). This is currently not a posibility in KpointsData.
  - full k-point grids when special methods are used

- the structure