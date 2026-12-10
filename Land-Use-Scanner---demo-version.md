The Land Use Scanner demo, also called the student edition, is a complete land use model of the Netherlands that you can download and run on your own computer. It is made for teaching: it shows how a land use model is set up, and you can change a scenario and see what happens. For research and policy work, see the other [[models|Models]].

## What is in it

| Item | In the demo |
|---|---|
| Area and grid | The Netherlands, in a grid of 100 m or 500 m |
| Period | From 2022, the year of the land use map, to 2050. Claims are given for 2030, 2040 and 2050 |
| Allocation | [Continuous](https://github.com/ObjectVision/LandUseModelling/wiki/Continuous-Allocation) and [discrete](https://github.com/ObjectVision/LandUseModelling/wiki/Discrete-Allocation), both available for every scenario |
| Land use types allocated by the model | Residential, industrial, recreation, nature, agriculture and building lots |
| Land use types read from a map | Infrastructure, water and exterior |
| Claim regions | Randstad, Intermediate and Peripheral, or the 12 provinces |
| Suitability factors | Current land use, policy maps, thematic maps and distance decay maps |
| Scenarios | Five, listed [below](#scenarios) |

The current land use comes from the land use statistics of Statistics Netherlands (CBS, NBBG2022), with reference date 1 January 2022. The province map comes from the CBS map of municipalities and neighbourhoods of 2025 and includes the large water areas. In the TreeView of the GeoDMS GUI, the Source and Descr of a data layer show where it comes from.

## Get it running

1. Install GeoDMS, as described in [Module 0 of the GeoDMS Academy](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-0,-Install-GeoDMS-GUI-and-setup-a-configuration). Use version 17.1 or later: version 17.0 takes minutes for a calculation that takes seconds in later versions.
2. [Download the model as a zip file](https://github.com/ObjectVision/LandUseModelling/archive/refs/heads/main.zip) and unzip it in a project folder, such as `D:\prj\LUS_demo`. You can also make a Git clone of the [repository](https://github.com/ObjectVision/LandUseModelling).
3. Open `lus_demo/cfg/demo.dms` in the GeoDMS GUI.
4. In the TreeView, go to `Simulations/A1_GE/Results/Continuous/LandUse` and open the map `predominant`. The model calculates what it needs for this map and shows the predominant land use per cell in 2050.

The assignment that goes with the demo is in the GeoDMS Academy: [Module 7](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-7,-Allocating-land-use) introduces the model, [7a](https://github.com/ObjectVision/GeoDMS_Academy/wiki/7a,-Getting-started) walks through its main functions and [7b](https://github.com/ObjectVision/GeoDMS_Academy/wiki/7b,-Land%E2%80%90use-allocation-exercise) is the exercise.

## Time and memory

Table 1 shows what a run takes at the default settings. Each run started from a closed model, so the time includes reading the data. The numbers come from a test in 2026 with GeoDMS 20.23.1 on a server with 32 logical processors and 64 GB of memory. The range covers the scenarios.

_Table 1. Calculation time and peak memory of one run._

| Run | Grid | Time | Peak memory |
|---|---|---|---|
| Continuous allocation, map of predominant land use | 100 m | 13 to 15 s | 3.3 to 3.7 GB |
| Continuous allocation, with evaluation indicators | 100 m | 16 to 17 s | 4.1 to 4.5 GB |
| Discrete allocation, map of land use | 100 m | 7 s | 5.3 to 5.6 GB |
| Continuous allocation, with evaluation indicators | 500 m | 7 s | 1.4 GB |
| Discrete allocation | 500 m | 4 s | 2.3 GB |

A laptop has fewer processors. Limited to 4 and 2 processors, the first run in Table 1 takes 28 and 48 seconds, at 3.8 GB. On a computer with 8 GB of memory the discrete allocation at 100 m is tight, and the 500 m grid is the better choice.

## Settings

The settings are in `lus_demo/cfg/demo.dms`, in the container `ModelParameters`.

_Table 2. Settings in `ModelParameters`._

| Setting | Default | Meaning |
|---|---|---|
| `ModelResolution` | `'100m'` | The grid: `'100m'` or `'500m'` |
| `RegioUnit_str` | `'RandstadIntermediatePeripheral'` | The claim regions: the three parts of the country or `'Provincie'` |
| `Advanced/StartYear` | 2022 | The year of the land use map; not before the base year of the claims |
| `Advanced/ModelYear` | 2050 | The year to simulate: a claim year or a year in between |
| `Advanced/NrOfIterations` | 200 | Number of [balancing iterations](https://github.com/ObjectVision/LandUseModelling/wiki/Continuous-Allocation#solving) in the continuous allocation. The loop always runs all of them |
| `Advanced/OverrelaxationFactor` | 1.9 | The power $\omega$ on the correction per iteration; stay below 2 |
| `Advanced/MaxTotalDeviation` | 100 ha | The total deviation from the claims below which the last iteration counts as converged |
| `Advanced/BetaFactor` | 1 m²/EUR | The scaling parameter $\beta$ of the continuous allocation |

With 200 iterations and factor 1.9, every land use type reaches at least 99.98% of its claim in all five scenarios (test of 2026, 100 m grid). The discrete allocation works with a minimum claim of 90% and a maximum claim of 110% of the claim of a region.

The other things to change are the weights in the scenario scripts and the claims:

- The suitability of each land use type is defined per scenario in `lus_demo/cfg/demo/ScenarioComponents`, in `A1.dms`, `A1_Policy.dms`, `A2.dms`, `B1.dms` and `B2.dms`. Most weights are 0 at the start, and setting them is the core of the assignment. The lines for the distance decay within 50 km are switched off with `//`, because they take about half of the calculation time. To use such a line, remove the `//`; otherwise its weight does nothing.
- The claims are in `lus_demo/data/Scenarioclaims/LUS_demo_additionalclaims.xlsx`. The sheet Explanation describes how they are built. To change a claim, edit the number in the sheet of that land use type; agriculture adjusts itself in the same province.

## Scenarios

_Table 3. The scenarios in the demo and how their claims are quantified._

| Scenario | Storyline | Growth in WLO 2025 | Spatial pattern in WLO 2025 |
|---|---|---|---|
| `A1_GE` | Global Economy | Hoog | Uitleg (urban expansion) |
| `A1_GE_Policy` | Starting point for a policy alternative, with the claims of `A1_GE` | Hoog | Uitleg (urban expansion) |
| `A2_TM` | Transatlantic Market | Laag | Uitleg (urban expansion) |
| `B1_SE` | Strong Europe | Hoog | Verdichting (densification) |
| `B2_RC` | Regional Communities | Laag | Verdichting (densification) |

The storylines come from the Welfare, Prosperity and Quality of the Living Environment study (CPB, MNP & RPB, 2006) and are described in [Appendix 7II of the GeoDMS Academy](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Appendix-7II,-Description-of-the-four-scenarios). The claims quantify these storylines with the WLO 2025 of PBL Netherlands Environmental Assessment Agency. Nature follows the Nature Network Netherlands and the Nature Outlook, building lots stay at their current area, and agriculture takes the rest, so that the claims of each province add up to zero. See [[Scenarios]] for the role of scenarios in general and [[Regional demand|Regional-demand]] for claims.

## Where things are

_Table 4. The main containers in the TreeView._

| Container | What it holds |
|---|---|
| `Current_situation` | Current land use, policy maps, thematic maps and distance decay maps |
| `Scenario_Components/Local_Suitability` | The suitability maps per scenario and land use type |
| `Scenario_Components/Regional_Demand` | The claims per scenario and land use type |
| `Scenario_Components/Exogenous_Landuse` | The land use types read from a map. Planned developments can be added here |
| `Simulations/<scenario>/Results/Continuous` | The result of the continuous allocation: `LandUse` and `Evaluation` |
| `Simulations/<scenario>/Results/Discrete` | The result of the discrete allocation; hidden unless the GUI shows hidden items |

The container `Evaluation` compares the result with the claims in total and per region, gives difference maps with the current situation and between scenarios, indicators of urbanisation and an estimate of flood risk. These indicators describe a result. They do not test whether its pattern is right; see [[Calibration and validation|Calibration-and-validation]].

## Land Use Scanner Suriname

For variation, there is a second teaching model of the same kind: the [Land Use Scanner Suriname](https://github.com/ObjectVision/LUS_Suriname). It was first built for policy work in Suriname and allocates the land use of 2025 on a grid of 250 m, starting from 2010, for two scenarios, one of which adds a proposed road. It has the same structure as the demo, with `ModelParameters`, continuous and discrete allocation and an `Evaluation` per scenario, and it runs on GeoDMS 17.1 or later. The [README](https://github.com/ObjectVision/LUS_Suriname#readme) describes how to get it running.

## How this relates to other documentation

This wiki explains the method and the [GeoDMS Academy](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-7,-Allocating-land-use) holds the exercises. The [GeoDMS wiki](https://github.com/ObjectVision/GeoDMS/wiki) documents the software. The configuration is licensed under the GNU GPL v3; this license does not cover the maps and other data in `lus_demo/data`.
