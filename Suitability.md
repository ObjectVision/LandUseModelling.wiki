Suitability (also called transition potential, utility or [[land use]] value) is a combination of factors that expresses the added value of allocating a resource to a purpose.

In the context of [[land use modelling|Land-use-modelling]]:
- resources are usually [land units](https://github.com/ObjectVision/LandUseModelling/wiki/Land-use#land-units), often organised as a grid of raster cells;
- purposes are usually [land use types](https://github.com/ObjectVision/LandUseModelling/wiki/Land-use#land-use-types);
- the added value is expressed as:
    1. a ratio (which relates to the name transition potential);
    2. a monetary yield per [land unit](https://github.com/ObjectVision/LandUseModelling/wiki/Land-use#land-units) or area per unit of time, say: $\frac{EUR}{m^2 \cdot year}$; or
    3. the capitalised value thereof, say: $\frac{EUR}{m^2}$; and
- suitability is operationalised as a set of value maps, one for each land use type.

A map can also have negative values, which mark a location as unsuitable for that type.

## Common factors

- Physical factors, such as soil type, determine the annual yield of specific production plans.
- Locational factors are usually taken as positive, representing interaction value, although a more physical interpretation as negative costs of transport and travel would make sense too. Examples are:
    - [accessibility](https://github.com/ObjectVision/AccessibilityModelling/wiki) measures; and
    - [neighbourhood enrichment](#neighbourhood-enrichment) or [neighbourhood potential](https://github.com/ObjectVision/GeoDMS/wiki/Neighbourhood-Potential) (also called [convolution](https://github.com/ObjectVision/GeoDMS/wiki/Convolution)).
- Transition costs of destruction and reconstruction are usually represented as one-time costs, which forces a modeller to think about [annualisation](https://en.wikipedia.org/wiki/Rate_of_return) or [capitalisation](https://www.investopedia.com/terms/c/capitalization.asp).
- Location-specific subsidies and taxes.
- Spatial planning restrictions, sometimes taken separately in allow maps.
- Physical restrictions on transition, which sometimes depend on time.

## Current land use

An allocation in [[Land Use Scanner]] starts from an empty map, so it does not retain current land use by itself. Land use has inertia, because converting land costs money. The suitability map of a type therefore includes a reference to the current land use, which works as a value for staying in place.

## Neighbourhood enrichment

Neighbourhood enrichment expresses how much more a land use type occurs around a location than in the study area as a whole. It is used in the context of [[EUClueScanner]] and, more generally, of [(Dyna-)CLUE](https://www.environmentalgeography.nl/site/data-models/data/clue-model/).

The neighbourhood enrichment $NE$ of $x$ in $R$ using kernel $K$ is the [neighbourhood potential](https://github.com/ObjectVision/GeoDMS/wiki/Neighbourhood-Potential) of a land use type $x$ divided by its mean enrichment $ME$, and zero if the mean enrichment is zero. The neighbourhood potential $NP$ is the [convolution](https://github.com/ObjectVision/GeoDMS/wiki/Convolution) of the land use type with a [kernel](https://github.com/ObjectVision/GeoDMS/wiki/Kernel) that defines a [distance decay](https://en.wikipedia.org/wiki/Distance_decay). The mean enrichment scales it with the share of the type in all land use $R$:

$$NE_i(x,R,K) := \frac{NP_i(x,K)}{ME_i(x,R,K)}$$

$$ME_i(x,R,K) := \frac{SUM(x)}{SUM(R)} \cdot NP_i(R,K)$$

Together this gives:

$$NE_i(x,R,K) = \frac{SUM(R)}{SUM(x)} \cdot \frac{NP_i(x,K)}{NP_i(R,K)}$$

If no values are cut off at the raster boundaries, then $\sum Convolution(v,K) = \sum v \cdot \sum K$. It follows that:

1. the unit of $\sum_i NP_i(v,K)$ equals the unit of $\sum_i v$ multiplied by the unit of $\sum_i K$;
2. the unit of $NP_i(x,K)$ equals the unit of $x$ multiplied by the unit of $SUM(K)$; and
3. $NE_i(x,R,K)$ has no unit.
