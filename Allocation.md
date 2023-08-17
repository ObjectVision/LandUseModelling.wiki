[[Land Use]] allocation is the process of the assignment of land resources to various usage purposes. Land-use allocation is the primary driver of [[land use change]].

- The allocation is [[discrete|Discrete Allocation]] when each [[unit of land|Land Unit]] is allocated to only one out of a limited set of [[Land Use Types]].
- The allocation is [[continuous|Continuous Allocation]] when each unit of land can have any non-negative amount of land use for each type up to a fixed total.

If the intensity of land use is spatially variant and/or different land use types don't exclude each other (multi-functional land use and/or land functions are (partially) abandoned), one needs quantitative allocation.

Both allocations require a [[suitability]] for each allocation alternative (thus, for each [[land use type | land use types]] there is a map that assigns a [[suitability]] to each land unit.

Furthermore, one can define restrictions per land use type on the total amount of allocated land.

When facing many land use types, allocation can also be [[nested | nested allocation]] if a type hierarchy makes sense. Sub-typing can also be done as a post-processing step. If the occurrence is also constrained per sub-type, one needs another round of allocation within the space allocated to the primary type. Subtyping can more often be done as unconstrained classification.

If there are only two land use types, only the difference between the two suitability maps matters, and one can use the [nth element](https://github.com/ObjectVision/GeoDMS/wiki/Nth_element) or [rth element](https://github.com/ObjectVision/GeoDMS/wiki/rth_element) function for the allocation (or use the weighted variants to implement quantitative allocation).