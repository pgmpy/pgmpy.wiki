## Pairwise Causal Discovery Algorithms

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
**Difficulty Rating:** Medium  
**Potential Mentors:** Ankur Ankan, Nimish Purohit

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
**Potential Mentors:** Ankur Ankan, Nimish Purohit

## Implement a Benchmarking framework

pgmpy includes a broad set of tools for causal discovery, conditional independence (CI) testing, and causal identification/effect estimation. In both research and practice, users often want to compare these methods on datasets. However, for most real-world problems, the causal ground truth is unknown, which makes meaningful evaluation difficult. As a result, users typically rely on simulated data where a known model is used to simulate data, and the known model is then used as the ground truth. 

In this project, we would like to make this process easier by building a flexible benchmarking framework that standardizes how pgmpy causal methods are evaluated both on simulated or real data (in the presence of ground truth). The resulting framework should have the following features:
- takes one or more **data simulators** (configurable data-generation procedures),
- takes one or more **method objects** for tasks such as causal discovery or CI testing,
- takes one or more **metrics** suitable for the task,
- runs the full set of experiments across combinations, and
- outputs results in a structured, reproducible format (e.g., tables/JSON, with optional summaries).

**Expected Time:** 350 hours  
**Difficulty Rating:** Medium  
**Potential Mentors:** Ankur Ankan, Nimish Purohit

## Expand Causal Discovery Algorithms

pgmpy already includes several causal discovery methods, but many newer methods have been proposed. These methods can perform better for certain datasets, support different data types, or are faster.
This project aims to expand the set of causal discovery algorithms available in pgmpy, with an emphasis on modern functional/SEM-based and continuous-optimization-based methods. We would like to add these new methods to pgmpy while maintaining a consistent API and sklearn compatibility. The methods to add are:

- **Functional / SEM-based methods**
  - **LiNGAM**
  - **DirectLiNGAM**

- **Continuous optimization-based methods**
  - **NOTEARS**
  - **DAGMA** (and related variants where feasible)

**Expected Time:** 350 hours  
**Difficulty Rating:** Medium  
**Potential Mentors:** Ankur Ankan, Nimish Purohit
