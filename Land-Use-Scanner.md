VU University Amsterdam and Object Vision have long-standing experience in integrated land use modelling. Research is done in both a [[national|Literature-about-land-use-modelling#dutch-applications]] and an [[international|Literature-about-land-use-modelling#international-applications]] context. Applications include studies into the future of agriculture in the Netherlands, deforestation in Surinam, climate impacts and adaptation measures. Most of this research was carried out for and with an operational land use model that integrates urban and non-urban types of land use, the Land Use Scanner.

## Model outline
Land Use Scanner is a GIS-based model for simulating and evaluating future land-use patterns, first described by Hilferink and Rietveld (1999). It treats all land uses together, usually in 10 to 20 classes that run from agriculture and nature to residential and industrial areas.

Each land-use class has two inputs. Suitability maps say per grid cell how attractive the location is for that class, based on local conditions such as the soil and on the surroundings, such as neighbouring land use or facilities within a certain distance. Regional demand says how much land the class needs in a region and usually comes from sector models outside Land Use Scanner. From these inputs the model produces a map of future land use per grid cell.

Two allocation procedures are available. [[Discrete allocation|Discrete Allocation]] gives each cell one dominant use, maximising total suitability while meeting regional demand (Koomen et al., 2008). [[Continuous allocation|Continuous Allocation]] gives each cell a mix of uses and lets them compete for the available space, following the discrete choice theory of McFadden (1978). Koomen et al. (2011a) describe the model versions in more detail.

The model is mainly used for what-if studies that compare scenarios or policy options. Because results can be produced quickly and shown on maps, it also serves as a means of communication between analysts and policymakers (Koomen et al., 2011a). Applications include projections for Flanders (De Moel et al., 2012), residential land use in the Elbe River Basin (Hoymann, 2010), flood risk along the Rhine (Te Linde et al., 2011) and climate adaptation in the European Union (Verburg et al., 2012).

<img align="right" width="600"  src="https://user-images.githubusercontent.com/48675272/216036118-61287b96-3f54-473c-bb30-ce849057f10e.jpg">

Land Use Scanner is usually one link in a chain of models, as Figure 1 shows. Results of other models provide its inputs, and its maps feed impact assessments, such as the work of PBL Netherlands Environmental Assessment Agency on flood risk (Rijken et al., 2013) and urban transformation (van Duinen et al., 2016). Results of impact models can in turn adjust suitability or demand. The LUISA platform of the Joint Research Centre of the European Commission is based on the same approach (EC-JRC, 2016; Lavalle et al., 2011).

Unlike models that focus on urban land use, such as UrbanSim (Waddell, 2002) and SLEUTH (Clarke et al., 1997), or on rural land use, such as ProLand (Möller and Kuhlmann, 1999), Land Use Scanner covers all types. It mostly simulates shifts from one class to another, which suits large transitions. UrbanSim also models changes within a class, such as where households choose to live, which suits more gradual change. Jacobs-Crisioni et al. (2017) discuss this as the difference between land cover and land function. Model versions with more economic logic, which come closer to the land market, narrow that difference (Borsboom-van Beurden and Zondag, 2011; Koomen et al., 2015).

For a fuller account, see [Claassens, J., Koomen, E., & Rijken, B. (2020). Linking socio-economic and physical dynamics in spatial planning. In S. Geertman, & J. Stillwell (Eds.), Handbook of Planning Support Science (pp. 383-396). Edward Elgar Publishing.](https://doi.org/10.4337/9781788971089.00036)

## Development
This integrated GIS-based land use model was developed in close cooperation with the Netherlands Environmental Assessment Agency (PBL), Geodan and the Agricultural Economics Research Institute (LEI). It has been under constant development since its conception, and most recently by the Netherlands Environmental Assessment Agency (PBL) and Object Vision for several urbanisation studies (e.g. <a href="https://www.pbl.nl/publicaties/grote-opgaven-in-een-beperkte-ruimte">PBL, 2021</a>).

The [GeoDMS framework](https://github.com/ObjectVision/GeoDMS) underlying Land Use Scanner is developed and maintained by the [Object Vision](https://www.objectvision.nl) company and also applied in other spatially explicit models. Examples include a land-use modelling framework for the European Commission that covers all member states of the European Union at a 100-metre resolution ([Lavalle et al., 2011](https://doi.org/10.1007/978-3-642-21928-3_5)) and the 2UP model that simulates urban development and population change around the globe ([Koomen et al., 2023](https://doi.org/10.1016/j.compenvurbsys.2022.101935)). A full account of the original Land Use Scanner is provided by [Hilferink and Rietveld (1999)](https://doi.org/10.1007/s101090050010), whereas recent applications are documented in a book by [Koomen and Borsboom-van Beurden (2011)](https://doi.org/10.1007/978-94-007-1822-7).

A fully functional demonstration version of the model is available as the [[Land Use Scanner demo|Land-Use-Scanner---demo-version]]. The current Dutch version is [RSopen](https://github.com/ObjectVision/RSopen/wiki/Introductie).

## Variants
Over the decades, many versions of the Land Use Scanner have been developed. [[Models]] lists the current versions and their status, including those for Germany and Suriname. The [Archive](https://github.com/ObjectVision/LandUseModelling/wiki/Archive) holds earlier versions and designs, such as:
- [[RSLight2021]]: used for the [Ruimtelijke verkenningen 2023](https://www.pbl.nl/publicaties/ruimtelijke-verkenning-2023-vier-scenarios-voor-de-inrichting-van-nederland-in-2050), and [Grote opgaven in een beperkte ruimte](https://www.pbl.nl/publicaties/grote-opgaven-in-een-beperkte-ruimte)
- [[Ruimtescanner XL]] (Dutch) differentiates change decisions/events into the layers:
   1. Land structure and infrastructure
   2. Building and land development
   3. usage of buildings and land (by households, companies, farming, etc.).
- [[Transformation Potential II]]

## Bibliography

* Borsboom-van Beurden, J. A. M., & Zondag, B. (2011). Developing a new, market-based land-use model. In E. Koomen & J. Borsboom-van Beurden (Eds.), Land-use modeling in planning practice (pp. 191-209). Dordrecht: Springer. 

* Clarke, K. C., Hoppen, S., & Gaydos, L. (1997). A Self-Modifying Cellular Automaton Model of Historical Urbanization in the San Francisco Bay Area. Environment and Planning B: Planning and Design, 24(2), 247-261.  

* De Moel, H., Koks, E. E., Dekkers, J. E. C., Lassche, M. R., & Bouwer, L. M. (2012). Methods for future land-use projections for Flanders. Amsterdam, The Netherlands: Institute for Environmental Studies Vrije Universiteit Amsterdam. 

* EC-JRC. (2016). LUISA Territorial Modelling Platform. Retrieved from https://ec.europa.eu/jrc/en/luisa 

* Hilferink, M., & Rietveld, P. (1999). Land Use Scanner: An integrated GIS based model for long term projections of land use in urban and rural areas. Journal of Geographical Systems, 1(2), 155-177.  

* Hoymann, J. (2010). Spatial allocation of future residential land use in the Elbe River Basin. Environment and Planning B: Planning and Design, 37(5), 911-928.  

* Jacobs-Crisioni, C., Diogo, V., & Baranzelli, C. (2017). Bridging the gap between function and cover in spatially explicit land-use models: The LUISA approach. Paper presented at the AGILE 2017: 20th conference on geo-information science, Wageningen. 

* Koomen, E., Diogo, V., Dekkers, J. E. C., & Rietveld, P. (2015). A utility-based suitability framework for integrated local scale land-use modelling. Computers, Environment and Urban Systems, 50, 1-14.  

* Koomen, E., Hilferink, M., & Borsboom-van Beurden, J. (2011a). Introducing Land Use Scanner. In E. Koomen & J. Borsboom-van Beurden (Eds.), Land-use modeling in planning practice (pp. 3-21). Dordrecht: Springer. 

* Koomen, E., Koekoek, A., & Dijk, E. (2011b). Simulating Land-use Change in a Regional Planning Context. Applied Spatial Analysis and Policy, 4(4), 223-247.  

* Koomen, E., Loonen, W., & Hilferink, M. (2008). Climate-change adaptations in land-use planning; a scenario-based approach. In L. Bernard, A. Friis-Christensen, & H. Pundt (Eds.), The European Information Society; Taking Geoinformation Science One Step Further (pp. 261-282). Berlin: Springer. 

* Koomen, E., Opdam, P., & Steingröver, E. (2012). Adapting complex multi-level landscape systems to climate change. Landscape ecology, 27(4), 469-471.  

* Lavalle, C., Baranzelli, C., Batista e Silva, F., Mubareka, S., Rocha Gomes, C., Koomen, E., & Hilferink, M. (2011). A High Resolution Land use/cover Modelling Framework for Europe: introducing the EU-ClueScanner100 model. In B. Murgante, O. Gervasi, A. Iglesias, D. Taniar, & B. O. Apduhan (Eds.), Computational Science and Its Applications - ICCSA 2011, Part I, Lecture Notes in Computer Science vol. 6782 (pp. 60-75). Berlin: Springer-Verlag. 

* McFadden, D. (1978). Modelling the choice of residential location. In A. Karlqvist, L. Lundqvist, S. F., & J. W. Weibull (Eds.), Spatial Interaction Theory and Planning Models (pp. 75-96). Amsterdam: North Holland Publishers. 

* Möller, D., & Kuhlmann, F. (1999). ProLand: A new approach to generate and evaluate land use options. Paper presented at the IX European Congress of Agricultural Economists, Warsaw, Poland. 

* Rijken, B., Bouwman, A., Van Hinsberg, A., Van Bemmel, B., Van den Born, G. J., Polman, N., Lindenhof, V., & Rijk, P. (2013). Regionalisering en kwantificering verhaallijnen Deltascenario's 2012. Technisch achtergrondrapport. Den Haag: P. v. d. L. L. W. UR. 

* Te Linde, A. H., Bubeck, P., Dekkers, J. E. C., De Moel, H., & Aerts, J. C. J. H. (2011). Future flood risk estimates along the river Rhine. Natural Hazards and Earth System Sciences, 11(2), 459-473.  

* van Duinen, L., Rijken, B., & Buitelaar, E. (2016). Transformatiepotentie: woningbouwmogelijkheden in de bestaande stad. Den Haag, Nederland: Uitgeverij PBL. 

* Verburg, P. H., Koomen, E., Hilferink, M., Pérez-Soba, M., & Lesschen, J. P. (2012). An assessment of the impact of climate adaptation measures to reduce flood risk on ecosystem services. Landscape ecology, 27(4), 473-486.  

* Waddell, P. (2002). Urbansim: modelling urban development for land use. Journal of the American Planning Association, 68(3), 297-314.  


 