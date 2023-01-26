<html>
<body>
<!--StartFragment--><p align="justify"><b>The Land Use Scanner model - Applications, model development, downloads &amp; exercises</b></p>
<p>VU University Amsterdam has a long-standing experience in integrated land use modelling.<img class="wp-image-97 alignright" src="https://spinlab.vu.nl/wp-content/uploads/2016/04/W_scenarios_midNL_550px-300x172.png" alt="W_scenarios_midNL_550px" width="415" height="238" /> Research is done in both a <a href="https://spinlab.vu.nl/publications/land-use-scanner-publications/#NL">national</a> and an <a href="https://spinlab.vu.nl/publications/land-use-scanner-publications/#EU">international</a> context. Applications include studies into the future of agriculture in the Netherlands, deforestation in Surinam, climate impacts and adaptation measures. Most of this research was carried out for and with an operational land use model that integrates urban and non-urban types of land use, the Land Use Scanner.</p>
<p>This integrated GIS-based land use model was first developed in close co-operation with the Netherlands Environmental Assessment Agency (PBL), Geodan and the Agricultural Economics Research Institute (LEI). It has been under constant development since its conception, and most recently by the Netherlands Environmental Assessment Agency (PBL) and Object Vision for several urbanisation studies (e.g. <a href="https://www.pbl.nl/publicaties/grote-opgaven-in-een-beperkte-ruimte">PBL, 2021</a>).</p>
<p>The <a href="https://github.com/ObjectVision/GeoDMS">GeoDMS framework</a> underlying <em>Land Use Scanner</em> is developed and maintained by the <a href="https://www.objectvision.nl">Object Vision</a> company and also applied in other spatially explicit models. Examples include a land-use modelling framework for the European Commission that covers all member states of the European Union at a 100-metres resolution (Lavalle et al., 2011) and the 2UP model that simulates urban development and population change around the globe (Koomen et al., 2023). A full account of the original<em> Land Use Scanner</em> is provided by <a href="https://spinlab.vu.nl/wp-content/uploads/2016/09/RS97MB2_BEWERKT.pdf">Hilferink and Rietveld (1999)</a>, whereas recent applications are documented in a book by <a href="http://10.1007/978-94-007-1822-7">Koomen and Borsboom-van Beurden (2011)</a>.</p>
<p>This website provides more information on the outline and characteristics of the model. A fully functional demonstration version of the model can be downloaded <a href="https://spinlab.vu.nl/support/tools/landusescanner/">here.</a></p>
<p><strong>Model Outline</strong></p>
<p>The Land Use Scanner is a GIS-based model that produces simulations of future land use, based on the integration of sector-specific inputs from dedicated models. The model is based on demand-supply interaction for land, with sectors competing for allocation within suitability and policy constraints. It uses a comparatively static approach that simulates a future state, in a limited number of time steps. Recent applications simulate land-use patterns in three subsequent time steps, whereas initial applications used only one or two.</p>
<p>Unlike many other land-use models the objective of the Land Use Scanner is not to forecast the <img class="wp-image-98 alignright" src="https://spinlab.vu.nl/wp-content/uploads/2016/04/140710_figuur1_4_550px-300x240.jpg" alt="140710_figuur1_4_550px" width="458" height="366" />dimension of land-use change but rather to integrate and allocate future land-use demand from different sector-specific models or experts. The next figure presents the basic structure of the Land Use Scanner model.</p>
<p>External regional projections of land-use change, which are usually referred to as demand or claims, are used as input for the model. These are land-use type specific and can be derived from, for example, sector-specific models of specialised institutes. The predicted land-use changes are considered as an additional demand for the different land-use types as compared with the present area in use for each land-use type.</p>
<p>The total of the additional demand and the present area for each land-use function is allocated to individual grid-cells based on the suitability of the cell. The definition of local suitability may incorporate a large number of spatial datasets referring to the following aspects that are discussed below: current land use, physical properties, operative policies and market forces generally expressed in distance relations to nearby land-use functions.</p>
<p align="justify"><b>Model Characteristics</b></p>
<p>Some general, <u>characteristic</u> features of Land Use Scanner are:</p>


Grid based | The model describes for all grids in a system the relative proportions of land to be used for a number of land use types. Model specification and software allow large numbers of grids. The present model version covering the Netherlands uses 100 by 100 meter grid cells.
-- | --
Integrated | The model provides an integration framework for sector-specific data bases and policy proposals by confronting these inputs in a spatial-analytical context.
Exhaustive | The model is exhaustive in the sense that all grids in a spatial unit (in most cases a country) are considered. All types of land use are explicitly considered; thus there are no remaining categories left untreated. The model can be formulated in such a way that transfers of wet grids (sea, lakes) into land are allowed.
Dynamic | The model deals with changes in land use taking into account present land use patterns. The suitabilities of the grids for certain types of land use are not assumed constant, but may change as the result of changes in land use in the course of time. Recent applications distinguish up to three time steps in simulation.
Satellite structure | The model is driven by forecasts at a national or regional level in terms of variables such as population, agricultural production, infrastructure, etc.
Policy oriented | Several types of sector-specific policies have strong spatial implications. Land Use Scanner makes these implications explicit. The model helps solving questions referring to the types of grids in which major policy conflicts can be expected to emerge. It can also be used to investigate the implications of sector-specific and macro policies for human settlement and land use patterns.


<p>The property of integration means that the Land Use Scanner can function as a tool to improve communication between analysts working in various fields of land use (for example urban functions versus agriculture versus natural land use). The model also helps to improve consistency between projections made in these fields. Thus a potential use of the Land Use Scanner is that is does not only function as a modelling tool, but also as a communication tool between analysts in various policy fields.</p><!--EndFragment-->
</body>
</html>




[Images/RuimteScanner.jpg]

## introduction

The Land Use Scanner (in Dutch: RuimteScanner) is a framework for [[land use modelling|home]], based on the [GeoDMS](https://github.com/ObjectVision/GeoDMS/wiki) software.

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
-   [Spinlab page](https://spinlab.vu.nl/research/spatial-analysis-modelling/land-use-scanner-model/)The Land Use Scanner model - Applications, model development, downloads & exercises

VU University Amsterdam has a long-standing experience in integrated land use modelling.
 Research is done in both a [national](https://spinlab.vu.nl/publications/land-use-scanner-publications/#NL) and an [international](https://spinlab.vu.nl/publications/land-use-scanner-publications/#EU) context. Applications include studies into the future of agriculture in the Netherlands, deforestation in Surinam, climate impacts and adaptation measures. Most of this research was carried out for and with an operational land use model that integrates urban and non-urban types of land use, the Land Use Scanner.

This integrated GIS-based land use model was first developed in close co-operation with the Netherlands Environmental Assessment Agency (PBL), Geodan and the Agricultural Economics Research Institute (LEI). It has been under constant development since its conception, and most recently by the Netherlands Environmental Assessment Agency (PBL) and Object Vision for several urbanisation studies (e.g. [PBL, 2021](https://www.pbl.nl/publicaties/grote-opgaven-in-een-beperkte-ruimte)).

The [GeoDMS framework](https://github.com/ObjectVision/GeoDMS) underlying Land Use Scanner is developed and maintained by the [Object Vision](https://www.objectvision.nl/) company and also applied in other spatially explicit models. Examples include a land-use modelling framework for the European Commission that covers all member states of the European Union at a 100-metres resolution (Lavalle et al., 2011) and the 2UP model that simulates urban development and population change around the globe (Koomen et al., 2023). A full account of the original Land Use Scanner is provided by [Hilferink and Rietveld (1999)](https://spinlab.vu.nl/wp-content/uploads/2016/09/RS97MB2_BEWERKT.pdf), whereas recent applications are documented in a book by [Koomen and Borsboom-van Beurden (2011)](http://10.0.3.239/978-94-007-1822-7).

This website provides more information on the outline and characteristics of the model. A fully functional demonstration version of the model can be downloaded [here.](https://spinlab.vu.nl/support/tools/landusescanner/)

Model Outline

The Land Use Scanner is a GIS-based model that produces simulations of future land use, based on the integration of sector-specific inputs from dedicated models. The model is based on demand-supply interaction for land, with sectors competing for allocation within suitability and policy constraints. It uses a comparatively static approach that simulates a future state, in a limited number of time steps. Recent applications simulate land-use patterns in three subsequent time steps, whereas initial applications used only one or two.

Unlike many other land-use models the objective of the Land Use Scanner is not to forecast the 
dimension of land-use change but rather to integrate and allocate future land-use demand from different sector-specific models or experts. The next figure presents the basic structure of the Land Use Scanner model.

External regional projections of land-use change, which are usually referred to as demand or claims, are used as input for the model. These are land-use type specific and can be derived from, for example, sector-specific models of specialised institutes. The predicted land-use changes are considered as an additional demand for the different land-use types as compared with the present area in use for each land-use type.

The total of the additional demand and the present area for each land-use function is allocated to individual grid-cells based on the suitability of the cell. The definition of local suitability may incorporate a large number of spatial datasets referring to the following aspects that are discussed below: current land use, physical properties, operative policies and market forces generally expressed in distance relations to nearby land-use functions.

Model Characteristics

Some general, characteristic features of Land Use Scanner are:

Grid based	The model describes for all grids in a system the relative proportions of land to be used for a number of land use types. Model specification and software allow large numbers of grids. The present model version covering the Netherlands uses 100 by 100 meter grid cells.
Integrated	The model provides an integration framework for sector-specific data bases and policy proposals by confronting these inputs in a spatial-analytical context.
Exhaustive	The model is exhaustive in the sense that all grids in a spatial unit (in most cases a country) are considered. All types of land use are explicitly considered; thus there are no remaining categories left untreated. The model can be formulated in such a way that transfers of wet grids (sea, lakes) into land are allowed.
Dynamic	The model deals with changes in land use taking into account present land use patterns. The suitabilities of the grids for certain types of land use are not assumed constant, but may change as the result of changes in land use in the course of time. Recent applications distinguish up to three time steps in simulation.
Satellite structure	The model is driven by forecasts at a national or regional level in terms of variables such as population, agricultural production, infrastructure, etc.
Policy oriented	Several types of sector-specific policies have strong spatial implications. Land Use Scanner makes these implications explicit. The model helps solving questions referring to the types of grids in which major policy conflicts can be expected to emerge. It can also be used to investigate the implications of sector-specific and macro policies for human settlement and land use patterns.

The property of integration means that the Land Use Scanner can function as a tool to improve communication between analysts working in various fields of land use (for example urban functions versus agriculture versus natural land use). The model also helps to improve consistency between projections made in these fields. Thus a potential use of the Land Use Scanner is that is does not only function as a modelling tool, but also as a communication tool between analysts in various policy fields.