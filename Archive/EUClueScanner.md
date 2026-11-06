_Archived page. It is kept for reference and not maintained; see the [[Archive]] and the current [[Models]]._

The EU-ClueScanner model is part of a multi-model framework that aims to produce policy-relevant information related to land-use change. Its clients were EC-DG-ENV and EC-JRC-B3, and it is the predecessor of [[LUISA]].

![image](https://user-images.githubusercontent.com/2284361/216068303-a21ad2e9-cbf3-4611-9123-922aeb7132f5.png)

It can support the creation of ex-ante assessments of policies that impact spatial developments. The framework is thus relevant to many different DGs of the Commission to help answer questions such as: what spatial developments are likely to occur in the coming decades? What possible impacts would a foreseen policy have on European land-use patterns, and how will these affect issues such as biodiversity? How will specific environmental protection policies and climate change adaptation measures influence spatial patterns?

![image](https://user-images.githubusercontent.com/2284361/216066366-dbd304ec-df33-4f1e-9bac-698c7f5178ac.png)

The model uses [[discrete allocation|Discrete-Allocation]] on a European grid of 100 m or 1 km, in time steps of one year, with claims at NUTS2 or more aggregated levels that come from other models such as LEITAP and IMAGE. A description and validation results are in [EU-ClueScanner100m: model description and validation results](https://www.academia.edu/28758734/EU_ClueScanner100m_model_description_and_validation_results).

## Transition potentials

This model calls its [[suitability]] the transition potential. Model traits set how it is calculated. A model trait is a parameter value inside a calculation template that adjusts the default implementation of a calculation step. In this model, traits specify:

1. the DynamicComponent in each TimeStep of the LandUseModels/JrcClueWrap calculation template, which can be Mnl100, Linear100 or Split100; and
2. the OutputGeneration in the ResultingState of each TimeStep.

In all three variants, the transition potential $TP_{ijt}$ for allocatable land unit $i$, allocatable land use type $j$ and time step $t$ is:

- $-5$ EUR/m² if the combination is not allowed; and
- a weighted sum of a suitability term and a neighbourhood term if it is allowed: $TP_{ijt} = (1 - W_j) S_{ij} + W_j N_{ijt}$, with $W_j$ the j-th entry of the scenario parameter vector Neighbourhood/Weight.

Whether a combination is allowed follows from the allowed matrix, combined with bottom-up rules that depend on age. The variants differ in how they make $S_{ij}$ and $N_{ijt}$ from these inputs:

- SuitabilityData_ij is a linear combination of factor map data, defined by _alloc1.txt_.
- DynamicNeighbourData_ijt is a linear combination, defined by _alloc2.reg_, of either [neighbourhood potentials](https://github.com/ObjectVision/GeoDMS/wiki/Neighbourhood-Potential) or [neighbourhood enrichments](https://github.com/ObjectVision/LandUseModelling/wiki/Suitability#neighbourhood-enrichment), depending on the definition of Rules/DynamicNeighbourExpr2. This expression can refer to Rules/DynamicNeighbourExpr0, the linear combinations of the non-scaled PotentialData factors, or to Rules/DynamicNeighbourExpr1, the linear combinations of the EnrichmentData factors. The EUCS100 model uses PotentialData.

### Mnl100

Mnl100 feeds the suitability and the neighbourhood term separately to the [exponential function](https://en.wikipedia.org/wiki/Exponential_function), and rescales each by its sum over all land use types to a value between 0 and 1, as in a multinomial logit:

$$S_{ij} = \frac{\exp(v_{ij})}{\sum_k \exp(v_{ik})} \qquad N_{ijt} = \frac{\exp(n_{ijt})}{\sum_k \exp(n_{ikt})}$$

Here, $v_{ij}$ is min_elem(MakeDefined(SuitabilityData_ij, -1000000.0), 80.0), defined by Rules/SuitabilityExpExpr. Undefined suitability data get a very negative value, and very positive values are capped at 80 to prevent numeric overflows in the exponential function. $n_{ijt}$ is min_elem(Alloc2/ConstWeight_j + DynamicNeighbourData_ijt, 80.0), defined by Rules/DynamicNeighbourExpExpr.

### Split100

Split100 replaces the multinomial logit transformation of Mnl100 with a binomial logit transformation, with the same $v_{ij}$ and $n_{ijt}$:

$$S_{ij} = \frac{\exp(v_{ij})}{1 + \exp(v_{ij})} \qquad N_{ijt} = \frac{\exp(n_{ijt})}{1 + \exp(n_{ijt})}$$

Split100 most closely resembles the calculation of transition potentials in DynaClue, especially when neighbourhood enrichment is used. Mnl100 and Linear100 more closely reproduce what has been estimated by the logistic regressions on suitability factors and neighbourhood enrichment or potential.

### Linear100

Linear100 does not transform the suitability and neighbourhood data to values between 0 and 1, but combines them directly with the weighting factor $W_j$:

$$TP_{ijt} = (1 - W_j) \cdot SuitabilityData_{ij} + W_j \cdot DynamicNeighbourData_{ijt}$$

All factors form a linear combination, which is more compatible with the hedonic pricing concept and with what has been estimated with the linear regression, especially when the action of the shadow prices is considered. Since shadow prices augment the transition potentials, and the transition potentials here are a linear combination of weighted suitability factors, both the shadow prices and the weights can be related to a monetary unit. Values can become much lower than -5.
