## Pairwise causal discovery algorithms

Causal discovery methods aim to infer causal relationships among random variables from observational data. pgmpy already includes several causal discovery methods under the `causal_discovery` module. This project proposes extending that module with **pairwise (bivariate) causal discovery** algorithms.

Pairwise causal discovery focuses on a simpler interface **two variables at a time** by estimating the causal direction between a pair (e.g., `X -> Y` vs. `Y -> X`). Despite the reduced scope, the problem is often *harder* in practice because it is generally not identifiable without additional assumptions. As a result, pairwise methods typically rely on stronger constraints on the data-generating process (e.g., additive noise structure, non-Gaussianity, distributional asymmetries) than many multivariate causal discovery approaches.

The main objectives of this project are:
1. Design base classes and a consistent API similar to the current causal discvoery methods.
2. Implement an initial set of pairwise algorithms:
     - **Additive Noise Models (ANM)**: regress in both directions and test independence of residuals.
     - **Information-Geometric Causal Inference (IGCI)**: exploits asymmetries between cause and effect distributions.
     - **Linear non-Gaussian (LiNGAM-style) bivariate direction**: direction based on non-Gaussianity/independence criteria under a linear model.

**Reference:** https://www.jmlr.org/papers/volume17/14-518/14-518.pdf  
**Expected Time:** 350 hours  
**Difficulty Rating:** Hard  
**Potential Mentors:** Ankur Ankan  

## Expand Linear Gaussian Bayesian Networks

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

**Expected Time:** 350 hours  
**Difficulty Rating:** Hard  
**Potential Mentors:** Ankur Ankan  

## Implement a Benchmarking framework

Both 

## Add new causal discovery algorithms

TODO: Make a list of causal discovery algorithms that should be added.

