[[Land Use]] allocation is the process of the assignment of land resources to various usage purposes. Land Use Allocation is considered as a main driver of [[land use change]].

-   The allocation is [[Discrete | Discrete_Allocation]] when each [[unit of land | Land_Unit]] is allocated to only one out of a limited set of [[Land Use Types]].
-   The allocation is [[Continuous | Continuous_Allocation]] when each unit of land can have any non-negative amount of land use for each type up to a fixed total.

If the intensity of land use is spatially variant and/or different land use types don't exclude each other (Multi Functional Land Use and/or land functions are (partially) abandoned, one needs [[Quantitative Allocation]].

Both allocations require a [[Suitability]] for each allocation alternative (thus, for each [[Land Use Types]] there is a map that assigns a [[Suitability]] to each Land Unit.

Furthermore, one can define restrictions per land use type on the total amount of allocated land.

When facing many land use types, allocation can also be [[nested | nested allocation]] if a type hierarchy makes sense. Sub-typing can also be done as a post processing step. If the occurrence is also constrained per sub-type, one needs another round of allocation within the space allocated to the main-type. Sub typing can more often be done as unconstrained classification.

If there are only two land use types, only the difference between the two suitability maps matters, and one can use the [nth element](https://github.com/ObjectVision/GeoDMS/wiki/Nth_element) or [rth element](https://github.com/ObjectVision/GeoDMS/wiki/rth_element) function for the allocation (or use the weighted variants to implement quantitative allocation).