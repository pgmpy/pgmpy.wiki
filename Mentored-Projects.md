If you are looking for a project to work on, have a look at some potential mentored projects below. Please feel free to suggest any other ideas. If you find any of the projects interesting or want to discuss them, please contact us on our Discord or mailing list.

## 1. Pairwise causal discovery algorithms

Causal discovery aims to infer causal relationships among random variables from observational data. pgmpy already includes several causal discovery methods under `pgmpy/causal_discovery`. This project proposes extending that module with **pairwise (bivariate) causal discovery** algorithms.

Pairwise causal discovery focuses on a simpler interface—**two variables at a time**—by estimating the causal direction between a pair (e.g., `X → Y` vs. `Y → X`). Despite the reduced scope, the problem is often *harder* in practice because it is generally not identifiable without additional assumptions. As a result, pairwise methods typically rely on stronger constraints on the data-generating process (e.g., additive noise structure, non-Gaussianity, distributional asymmetries) than many multivariate causal discovery approaches.

The main objectives of this project are: 
Project objectives

1. Design base classes and a consistent API similar to the current causal discvoery methods.
2. Implement an initial set of pairwise algorithms:
     - **Additive Noise Models (ANM)**: regress in both directions and test independence of residuals.
     - **Information-Geometric Causal Inference (IGCI)**: exploits asymmetries between cause and effect distributions.
     - **Linear non-Gaussian (LiNGAM-style) bivariate direction**: direction based on non-Gaussianity/independence criteria under a linear model.

Reference: https://www.jmlr.org/papers/volume17/14-518/14-518.pdf

## 2. Benchmarking framework

Design and implement a benchmarking framework for causal discovery and CI tests.

## 3. Add new causal discovery algorithms

TODO: Make a list of causal discovery algorithms that should be added.

## 4. Add features to the Linear Gaussian Bayesian Network class

pgmpy currently provides three Bayesian Network (BN) classes designed for different variable types:

1. **Discrete Bayesian Network**: for fully discrete datasets  
2. **Gaussian Bayesian Network**: for fully continuous Gaussian datasets  
3. **Functional Bayesian Network**: for datasets containing a mix of continuous, discrete, and ordinal variables  

Each BN class has two core components:

- **Network structure**: the directed acyclic graph (DAG) defining dependencies  
- **Parameterization**: the conditional distributions associated with the structure  

At present, all three implementations share a common structural representation (they inherit from the `DAG` class), but each class defines its own parameterization and exposes a slightly different set of methods. In the longer term, pgmpy would benefit from a unified BN interface: a single BN class whose behavior is determined by the chosen parameterization (discrete, Gaussian, or functional). Since the current codebase uses three separate classes, a practical first step toward this unification is to align their capabilities and APIs.

This project focuses on improving feature parity by extending the Linear Gaussian BN functionality. Proposed tasks include:

1. **Expand simulation support for Linear Gaussian BNs**
   - Add support for **virtual evidence** during simulation.
   - Add support for **missing-data simulations** (e.g., generating samples with missingness patterns, or simulating under partially observed settings).

2. **Extend parameter learning for Linear Gaussian BNs**
   - Enhance the `fit` method to support **Bayesian estimation** (in addition to existing estimation approaches, if any).
   - Based on Bayesian estimation support, implement `fit_update` to enable **online learning** (incremental updates as new data arrives).


# Older Projects

## 1. Implement classes for representing Maximal Ancestral Graphs (MAGs) and Partial Ancestral Graphs (PAGs)

Some structure learning / causal discovery algorithms, such as Fast Causal Inference (FCI), output a PAG/MAG. Unlike Directed Acyclic Graphs (DAGs) and PDAGs (Partial Directed Acyclic Graphs), PAGs and MAGs can potentially have four different types of edges: directed (->, <-), bidirected (<->), partially directed (o->, <-o), and nondirected (o-o). Currently, pgmpy internally uses networkx for representing DAGs and CPDAGs; however, networkx doesn't offer a straightforward way to represent these different types of edges. One potential way to represent all these different edge types in networkx is to specify edge attributes. For example:

```python
import networkx as nx

# directed ( X -> Y ) 
nx.DiGraph([('X', 'Y')])

# bidirected ( X <-> Y )
nx.DiGraph([('X', 'Y'), ('Y', 'X')])

# partial directed ( X o-> Y )
G = nx.DiGraph([('X', 'Y'), ('Y', 'X')])
G['Y']['X']['type'] = 'o'

# non-directed (X o-o Y )
G = nx.DiGraph([('X', 'Y'), ('Y', 'X')])
G['X']['Y']['type'] = 'o'
G['Y']['X']['type'] = 'o'
```
We would also want graph traversal algorithms to be consistent with this representation. Ideally, be the end of the project we should have:
1. Two base classes MAG and PAG for representing these graphs, similar to DAG and CPDAG: https://github.com/pgmpy/pgmpy/blob/dev/pgmpy/base/DAG.py
2. We would want to figure out a way such that graph traversal algorithms and algorithms dependent on them (such as d-separation) work as expected.

References
1. https://www.jmlr.org/papers/volume9/zhang08a/zhang08a.pdf
2. https://arxiv.org/pdf/1302.4983

## 2. Make Linear Gaussian Bayesian Networks and Structural Equation Models interoperable
Theoretically, there is a significant overlap between Linear Gaussian Bayesian Networks (BNs) and Structural Equation Models (SEM), with two main differences:
1. SEMs include explicit error terms.
2. SEMs permit error correlation.

Given these similarities, Linear Gaussian BNs can be viewed as a special case of SEMs. Currently, pgmpy has separate implementations for Linear Gaussian BN and SEM. This project aims to integrate these two 
models and make them interoperable while sharing some of the current algorithm implementations. More details on exact changes still to be decided. 
