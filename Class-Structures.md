### Models Class Structure
Link: https://s33.postimg.org/qfuaemwin/model.png
![Models class structure](https://s33.postimg.org/qfuaemwin/model.png)
Dot code:
```dot
digraph Model {
  "nx.DiGraph" -> "DirectedGraph"
  "nx.DiGraph" -> "NoisyOrModel"
  "DirectedGraph" -> "BayesianModel"
  "DirectedGraph" -> "DynamicBayesianModel"
  "BayesianModel" -> "NaiveBayes"
  "BayesianModel" -> "LinearGaussianBayesianNetwork"
  "nx.Graph" -> "UndirectedGraph"
  "UndirectedGraph" -> "MarkovModel"
  "UndirectedGraph" -> "ClusterGraph"
  "UndirectedGraph" -> "FactorGraph"
  "ClusterGraph" -> "JunctionTree"
  "object" -> "MarkovChain"
}
```
### Parameterization Class Structure
Link: https://s33.postimg.org/dpq216tlr/parameterization.png
![Parametrization Class Structure](https://s33.postimg.org/dpq216tlr/parameterization.png)
Dot code:
```dot
digraph Parameterization {
  "object" -> "BaseFactor"
  "object" -> "FactorSet"
  "object" -> "BaseDiscretizer"
  "object" -> "BaseDistribution"
  "BaseDiscretizer" -> "RoundingDiscretizer"
  "BaseDiscretizer" -> "UnbiasedDiscretizer"
  "BaseFactor" -> "ContinuousFactor"
  "ContinuousFactor" -> "LinearGaussianCPD"
  "BaseFactor" -> "DiscreteFactor"
  "DiscreteFactor" -> "TabularCPD"
  "DiscreteFactor" -> "JointProbabilityDistribution"
  "BaseDistribution" -> "CustomDistribution"
  "BaseDistribution" -> "GaussianDistribution"
}
```