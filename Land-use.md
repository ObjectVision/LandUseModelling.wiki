Land use describes the [functional use of land](https://en.wikipedia.org/wiki/Land_use). It differs from [land cover](https://en.wikipedia.org/wiki/Land_cover), which describes the elements and materials found at the surface of land. An example of a land cover classification is the European [Corine Land Cover](https://www.eea.europa.eu/publications/COR0-landcover) database.

A land use model divides the study area into [land units](#land-units) and classifies the use of each unit into a limited set of [land use types](#land-use-types).

## Land use types

A land use type, also called a land use class, is one of the categories into which a model divides land use. A model that covers all land use usually has 10 to 20 types, running from agriculture and nature to residential and industrial areas.

A model treats a land use type in one of two ways:

- Endogenous land use types are allocated by the model. Each has a [[suitability]] map and a [[regional demand|Regional-demand]].
- Exogenous land use types are read from a map and stay out of the [[allocation]], such as infrastructure and water. Planned changes, such as a new railway line, enter the same way.

The [[Land Use Scanner demo|Land-Use-Scanner---demo-version]] has nine types: six endogenous and three exogenous.

A type earns its place when it has its own demand and its own preference for locations. Types that compete for the same locations in the same way can be merged, which keeps the model simpler. When a model needs many types, a hierarchy can help: first allocate main types, then divide them into subtypes (see [nested allocation](https://github.com/ObjectVision/LandUseModelling/wiki/Allocation#nested-allocation)).

## Land units

A land unit is the smallest geographic element in land use modelling. Land units can be parcels, administrative regions or grid cells. A model assumes that land use characteristics can be related to land units and that these units are relatively homogeneous.

The size of the land units helps to decide between the two main allocation methods:

- When land units are small, one can reasonably assume that their use is homogeneous or of one type at a specific moment (think of crop rotation), and a [[discrete allocation|Discrete-Allocation]] model may be appropriate.
- When land units are larger, they are often heterogeneous but change less over time, and a [[continuous allocation|Continuous-Allocation]] may be better.

## Land-use change

Land use changes over time through:

- the [[allocation]] of land to various demands; and
- natural processes, such as changes in natural vegetation.

A land use model mostly simulates shifts from one land use type to another, which suits large transitions. Changes within a type, such as where households choose to live, need a more detailed description of land use; [[Land Use Scanner]] discusses this difference.
