## Introduction

Discrete allocation is the allocation of resources (e.g. land units) to a set of categories (e.g. land use types) based on the [[suitability]] of each resource for each category and restrictions on the number of resources that should be allocated to a category. Discussed here is the allocation that maximises total suitability by offsetting relative suitability differences; this is in contrast with step-by-step allocation where a strict order of land use categories or allocation priorities is defined, or a sorted allocation according to transition potentials that operates as a greedy highest values first allocation that doesn't take alternatives and their opportunity costs into account.

## Problem formulation

Every land unit gets exactly one land use type. Of all assignments that respect the claims, the model takes the one with the highest total suitability:

- $\max \sum\limits\_{ij}{X_{ij} S_{ij}}$

subject to:

- $X_{ij} \\ge 0$ for each $i$ and $j$;  
- $\sum\limits\_{j}{X_{ij}} = 1$ for each $i$;  
- $L_{jr} \\le \\sum\\limits_{i}{X_{ij}} \\le H_{jr}$ for each $j$ and $r$ for which claims are specified;  

where $i$ is a land unit, $j$ a land use type and $r$ a claim region. $X_{ij}$ is the share of land unit $i$ that goes to type $j$, $S_{ij}$ the suitability of $i$ for $j$, and $L_{jr}$ and $H_{jr}$ are the lower and upper claim of type $j$ in region $r$.

Each land use type has its own set of claim regions. Regions of different types may overlap, but within one type a land unit belongs to one region only.

The constraints allow fractions, yet the outcome is all or nothing. Every $X_{ij}$ appears in exactly two constraints, that of its land unit and that of its claim, which makes this a network flow problem. If the claims are whole numbers and can be met, it has an optimal solution in which each $X_{ij}$ is 0 or 1.

This places discrete allocation among the transportation problems ([Schrijver, 2003](https://link.springer.com/book/9783540443896)). Its closest relative is the [semi assignment problem](#semi-assignment-problem), which it extends in two ways: the claim regions of different types may overlap, and a claim has separate lower and upper bounds.

The solution can be read as a market outcome. Each claim has a shadow price, and each land unit goes to the type with the highest sum of suitability and shadow price. [[Continuous allocation]] takes the same inputs and kinds of claims and balances them in a comparable way, but it divides a land unit among types. In theory the continuous model approaches the discrete one as its scaling parameter $\beta$ grows without limit, but that limit cannot be used in a calculation. [Loonen & Koomen (2009)](https://hdl.handle.net/1871/32619) compare the two algorithms and their performance.

For the background of this formulation in the Land Use Scanner, see [Koomen, Hilferink & Borsboom-van Beurden (2011)](https://doi.org/10.1007/978-94-007-1822-7_1).

## Semi assignment problem

The semi assignment problem (SAP), also known as lambda assignment or simple b-matching, is the simplest form of this problem ([Volgenant, 1996](https://doi.org/10.1016/0305-0548(96)00010-X)). Each destination needs one unit: here the land units are the destinations and the land use types the sources. For given suitabilities $S_{ij}$, it asks for the $X_{ij} \ge 0$ that solve:

$\max \sum\limits_{ij}{X_{ij} S_{ij}}$ subject to

$\sum\limits_{i}{X_{ij}} \le b_j$ for each $j$, and $\sum\limits_{j}{X_{ij}} = 1$ for each land unit $i$.

A discrete allocation problem reduces to this form when all of the following hold: land units have the same area (such as the raster cells of an equal-area projection of the Earth's surface), land use types are mutually exclusive, the intensity of land use does not vary by location, and each land use type has one claim without bandwidth for the whole study area.

It differs in two ways from the discrete allocation above:

1. $b_j$ only enables strict equality claims, so this formulation allows no slack between a minimum and a maximum claim.
2. Claims are not related to regions, although formally this restriction can be circumvented by defining a separate land use type for each region and assigning prohibitive negative values to the suitability of those types in other regions.

SAP is a generalisation of the [linear assignment problem](https://en.wikipedia.org/wiki/Assignment_problem) and a specialisation of the [transportation problem](https://en.wikipedia.org/wiki/Transportation_problem).

## Implementation in GeoDMS

In GeoDMS, the [discrete alloc](https://github.com/ObjectVision/GeoDMS/wiki/Function-discrete-alloc) function is implemented according to the scaling ideas described in ([Tokuyama & Nakano, 1995](https://doi.org/10.1137/S0097539792236729)), where degenerated cases have been handled by virtual perturbation as described in ([Edelsbrunner & Mücke, 1990](https://arxiv.org/abs/math/9410209)) with perturbation $S_{ij}\left(\epsilon\right) := S_{ij} + \epsilon \cdot i \cdot j $, as described under "SMALL PERTURBATIONS" in [DiscrAlloc.cpp](https://github.com/ObjectVision/GeoDMS/blob/main/geo/dll/src/DiscrAlloc.cpp).

The number of variables, land units times land use types, is too large for a general solver. The function therefore first solves a smaller version of the problem, with a sample of the land units and scaled-down claims, and scales up in steps. At each step it adjusts the shadow prices of the claims and moves land units along the cheapest path between claims, using priority queues ordered by the cost of moving a land unit from one type to another. The computing time grows with the number of land units times the number of claims.

The [discrete allocation](https://github.com/ObjectVision/GeoDMS/wiki/Discrete-Allocation) page of the GeoDMS wiki describes the inputs, the results and the test of whether a solution exists, and links to a [worked configuration](https://github.com/ObjectVision/GeoDMS/wiki/Discrete-Allocation-Example).

## Additional notes

If there are only two land use types, only the difference between the two suitability maps matters, and one can use the [nth element](https://github.com/ObjectVision/GeoDMS/wiki/Nth_element) or [rth element](https://github.com/ObjectVision/GeoDMS/wiki/rth_element) function for the allocation (or use the weighted variants to implement quantitative allocation).

Discrete allocation can also be used to aggregate a discrete map (aka [Downsampling](http://en.wikipedia.org/wiki/Downsampling)) to larger zones or raster-cells while keeping the total area's constant or within bounds by using the amount of each land use type in or near an aggregate unit as suitability for that type and the total areas as claims (rounded down as minimum claim and rounded up as maximum claim). 

When applied iteratively and incorporating dynamic neighbourhood enrichment, one can simulate land-use change caused by natural processes. In contrast, minimum demands and/or maximum land-use restrictions (as specified by the claims) are maintained. When applied iteratively, with feedback from future (neighbourhood-dependent) yields on the current suitability, one can model a time-consistent market equilibrium.


## Applications

[[Land Use Scanner]] offers discrete allocation next to continuous allocation, and the [[demo|Land-Use-Scanner---demo-version]] contains both. The [RSopen wiki](https://github.com/ObjectVision/RSopen/wiki/Modelstructuur-op-hoofdlijnen) describes where the current Dutch model uses it.

In [[LUISA]] and its predecessor [[EUClueScanner]], the suitabilities for discrete allocation are called transition potentials. [Three variants](https://github.com/ObjectVision/LandUseModelling/wiki/EUClueScanner#transition-potentials) exist for calculating them: Mnl100, the default and most used, Split100 and Linear100.
