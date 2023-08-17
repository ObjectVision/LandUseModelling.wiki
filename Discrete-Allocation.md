Discrete allocation is the [[allocation]] of resources (f.e. land units) to a set of categories (f.e. land use categories) based on the suitability of each resources for each category and restrictions on the number of resources that should be allocated to a category.

In the context of the GeoDMS and its applications, it is defined as finding the *X*<sub>*ij*</sub> \>  = 0 for each land unit *i* and land use type *j* that solves the following [[semi assignment problem]] for given suitabilities *S*<sub>*ij*</sub>:

$\max \sum\limits\_{ij}{X\_{ij} S\_{ij}}$ subject to each claim *j*: $ClaimMin_j \\le \\sum\\limits_{i}{X_{ij}} \\le ClaimMax_j$ and for each land unit *i*: $\\sum\\limits_{j}{X_{ij}} = 1$

Thus *X*<sub>*ij*</sub> represents whether land unit i is allocated to land use type j and only one single allocation per land unit is allowed.

If there are only two land use types, only the difference between the two suitability maps matters, and one can use the [nth element](https://github.com/ObjectVision/GeoDMS/wiki/Nth_element) or [rth element](https://github.com/ObjectVision/GeoDMS/wiki/rth_element) function for the allocation (or use the weighted variants to implement quantitative allocation).

Discrete allocation can also be used to aggregate a discrete map (aka [Downsampling](http://en.wikipedia.org/wiki/Downsampling)) to larger zones or raster-cells while keeping the total area's constant or within bounds by using the amount of each land use type in or near an aggregate unit as suitability for that type and the total areas as claims (rounded down as minimum claim and rounded up as maximum claim). 

When applied iteratively and by incorporation of dynamic neighbourhood enrichment, one can simulate land-use change caused by natural processes while minimum demands and/or maximum land-use restrictions (as specified by the claims) are maintained. When applied iteratively with feedback from future (neighbourhood-dependent) yields on the current suitability, one can model a time-consistent market equilibrium.

In the GeoDms, discrete allocation can be done with the function: [discrete alloc](https://github.com/ObjectVision/GeoDMS/wiki/Function-discrete-alloc).

## applications

### [[Land Use Scanner]]


### [[LUISA]]
In [[Luisa]], the suitabilities for discrete allocation are called _transition potentials_ and there are three [[modeltraits]] for calculating them:
- [[Mnl100]] (the default and mostly used)
- [[Split100]]
- [[Linear100]]