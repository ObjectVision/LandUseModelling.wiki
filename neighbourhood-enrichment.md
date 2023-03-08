Neighbourhood Enrichment (aka NE) of *x* in *R* using kernel *K* is defined (in the context of the [[EuClueScanner]], or more generic in the
context of (dyna-)[Clue](https://www.environmentalgeography.nl/site/data-models/data/clue-model/))
as:

[Neighbourhood Potential](https://github.com/ObjectVision/GeoDMS/wiki/Neighbourhood-Potential) (the [convolution](https://github.com/ObjectVision/GeoDMS/wiki/Convolution) of a specific land use type with a specific [kernel](https://github.com/ObjectVision/GeoDMS/wiki/Kernel) defining a [distance decay](https://en.wikipedia.org/wiki/Distance_decay) divided by the MeanEnrichment for that type and kernel (and zero if MeanEnrichment is zero).

MeanEnrichment of a [[land use type|Land Use Types]] and kernel is defined as the sum of the occurrence of a land use type divided by the sum of the potential to any land use using the same kernel, AKA the potential potential.

Or mathematically:

$$ \\begin{align} NE_rc(x,R,K) &:= {NP_rc(x, K) \\over ME_i(x,R,K)} \\\\
\\\\ ME_i(x,R,K) &:= {{SUM(x) / SUM(R)} \\over NP_i(R, K)} \\\\
\\end{align} $$

with ***NP<sub>rc</sup>***(***v***,***K***) defined as the convolution of ***v*** using kernel ***K***.

thus:
$NE_i(x,R,K) := {SUM(R) \\over SUM(x)} \\times {NP_i(x, K) \\over  NP_i(R, K)}$

Note that if no values are cut off at the raster boundaries, then ∑Convolution(***v***,***K***) = ∑***v*** × ∑***K***, from which follows that:
   1. The unit of $\\sum\\limits_i NP_i(v, K)$ is equal to the unit of the $\\sum\\limits_i v$ multiplied with the unit of $\\sum\\limits_i K$.
   2. The unit of ***NP***<sub>***i***</sub>(***x***,***K***) is equal to the unit of x multiplied with the unit of SUM(K).
   3. The unit of ***NE***<sub>***i***</sub>(***x***,***R***,***K***) is 1.