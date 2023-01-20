[Images/RuimteScanner.jpg]

## introduction

The Land Use Scanner (in Dutch: Ruimtescanner) is a framework for [[land use modelling|home]], based on the [GeoDMS](https://github.com/ObjectVision/GeoDMS/wiki) software.

In the last twenty years it is (in) use(d) for various spatial planning projects, mainly in the Netherlands. The framework is also used in applications in Belgium, Germany, Suriname, Honduras, Bangladesh.

## characteristics

-   The Ruimtescanner was initially developed at a 500 meter [gridcell](https://github.com/ObjectVision/GeoDMS/wiki/Grid-data) level (approximately 193.000 cells). Recent versions calculate mainly at a 25 or 100 meter grid level (approximately 144 million or 9 million cells).
-   The Ruimtescanner works with claims at different regional levels (corop, province, agricultural region).

## allocation

1.   a [[logit based model | Continuous Allocation]] to calculate probabilities of future land use. This method uses an [Iterative Proportional Fitting](https://en.wikipedia.org/wiki/Iterative_proportional_fitting) procedure to make the allocated land use fit with the given regional land use claims.
2.   a [[discrete allocation method | Discrete Allocation]] that generates an allocation with maximum total suitability within the constraints of the regional land use claims. This method uses a scaling algorithm for the [[Semi Assignment Problem]].

## partners

We developed the Ruimtescanner together with the Netherland Environmental Assessment Agency [PBL](https://www.pbl.nl) and the [SPINlab team of the Vrije Universiteit Amsterdam](https://spinlab.vu.nl/research/spatial-analysis-modelling/land-use-scanner-model/).

## demo

A demo version of the Land Use Scanner can be downloaded from this [repository](https://github.com/ObjectVision/LandUseModelling/archive/refs/heads/main.zip). For more info see the documentation in this wiki about this [[demo version |Land-Use-Scanner---demo-version]]. 

## variants
Over the decades, many versions of the Land Use Scanner have been developed, such as:
- [[RSLight]]
- [[RSLight2021]]
- [[Ruimtescanner XL]] (Dutch) differentiates change decisions/events into the layers:
   1.  Land structure and infrastructure
   2.  Building and land development
   3.  usage of buildings and land (by households, companies, farming, etc.).
- [[Transformation Potential II]]

## links

-   [[Articles | Land_Use_Modelling#Articles]]
-   [PBL page](https://www.pbl.nl/modellen/RS-RuimteScanner)
-   [Spinlab page](https://spinlab.vu.nl/research/spatial-analysis-modelling/land-use-scanner-model/)