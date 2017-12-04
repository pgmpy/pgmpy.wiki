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
### Inference Class Structure
Link: https://s33.postimg.org/eta6deebj/inference.png
![Inference Class Structure](https://s33.postimg.org/eta6deebj/inference.png)
Dot code:
```dot
digraph Inference {
  "object" -> "Inference"
  "object" -> "BaseEliminationOrder"
  "BaseEliminationOrder" -> "WeightedMinFill"
  "BaseEliminationOrder" -> "MinNeighbours"
  "BaseEliminationOrder" -> "MinWeight"
  "BaseEliminationOrder" -> "MinFill"
  "Inference" -> "DBNInference"
  "Inference" -> "VariableElimination"
  "Inference" -> "BeliefPropagation"
  "Inference" -> "Mplp"
}

```
### Learning class structure
Link: https://s33.postimg.org/ceiaspxzz/learning.png
![Learning class Structure](https://s33.postimg.org/ceiaspxzz/learning.png)
Dot code:
```dot
digraph Learning {
  "object" -> "BaseEstimator"
  "BaseEstimator" -> "ParameterEstimator"
  "BaseEstimator" -> "StructureEstimator"
  "ParameterEstimator" -> "MaximumLikelihoodEstimator"
  "ParameterEstimator" -> "BayesianEstimator"
  "BaseEstimator" -> "StructureScore"
  "StructureScore" -> "BDeuScore"
  "StructureScore" -> "BICScore"
  "StructureScore" -> "K2Score"
  "StructureEstimator" -> "ConstrainedBasedEstimator"
  "StructureEstimator" -> "ExhaustiveSearch"
  "StructureEstimator" -> "HillClimbSearch"
}
```