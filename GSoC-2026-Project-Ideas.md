**Note: For people interested in applying for GSoC or ESoC, we strictly require at least one contribution/PR to the package for your application to be considered.**

## Pairwise Causal Discovery Algorithms

Causal discovery methods aim to infer causal relationships among random variables from observational data. pgmpy already includes several causal discovery methods under the `causal_discovery` module. This project proposes extending that module with **pairwise (bivariate) causal discovery** algorithms.

Pairwise causal discovery focuses on a simpler interface **two variables at a time** by estimating the causal direction between a pair (e.g., `X -> Y` vs. `Y -> X`). Despite the reduced scope, the problem is often *harder* in practice because it is generally not identifiable without additional assumptions. As a result, pairwise methods typically rely on stronger constraints on the data-generating process (e.g., additive noise structure, non-Gaussianity, distributional asymmetries) than many multivariate causal discovery approaches.

The main objectives of this project are:
1. Design base classes and a consistent API similar to the current causal discovery methods.
2. Implement an initial set of pairwise algorithms:
     - **Additive Noise Models (ANM)**: regress in both directions and test independence of residuals.
     - **Information-Geometric Causal Inference (IGCI)**: exploits asymmetries between cause and effect distributions.
     - **Linear non-Gaussian (LiNGAM-style) bivariate direction**: direction based on non-Gaussianity/independence criteria under a linear model.

**Reference:** https://www.jmlr.org/papers/volume17/14-518/14-518.pdf  
**Expected Time:** 350 hours  
**Difficulty Rating:** Medium  
**Potential Mentors:** Ankur Ankan, Nimish Purohit

## Implement a Benchmarking framework

pgmpy includes a broad set of tools for causal discovery, conditional independence (CI) testing, and causal identification/effect estimation. In both research and practice, users often want to compare these methods on datasets. However, for most real-world problems, the causal ground truth is unknown, which makes meaningful evaluation difficult. As a result, users typically rely on simulated data where a known model is used to simulate data, and the known model is then used as the ground truth. 

In this project, we would like to make this process easier by building a flexible benchmarking framework that standardizes how pgmpy causal methods are evaluated both on simulated or real data (in the presence of ground truth). The resulting framework should have the following features:
- takes one or more **data simulators** (configurable data-generation procedures),
- takes one or more **method objects** for tasks such as causal discovery or CI testing,
- takes one or more **metrics** suitable for the task,
- runs the full set of experiments across combinations, and
- outputs results in a structured, reproducible format (e.g., tables/JSON, with optional summaries).

Other relevant packages/papers:
1. https://github.com/surajjunni/UPREVE
2. https://causalbench.org/home/benchmarks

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

## Expand Causal Identification Module

pgmpy already supports several graphical causal identification strategies, such as the backdoor criterion, frontdoor criterion, and instrumental variables. These existing methods are role-based: they inspect the causal graph and assign roles to nodes (e.g., identifying a valid adjustment set or instrument). While intuitive, role-based methods are incomplete, and they cannot identify every causal effect that is theoretically identifiable from the graph.

This project proposes extending pgmpy's identification capabilities with non-role based identification methods. Unlike role-based approaches, these algorithms output a closed-form formula over observed distributions for the target causal effect, or return a failure when identification is not possible. Compared to role-based methods, these algorithms can identify more causal effects in the model. For example, the ID algorithm is complete for semi-Markovian models, strictly subsuming what backdoor, frontdoor, and IV criteria can achieve individually.


The main objectives of this project are:

1. Design and implement a symbolic probability expression class to represent the distribution formulas output by identification algorithms (marginals, conditionals, interventional distributions, products, and summations over variable subsets). The class should support simplification and pretty-printing (e.g., LaTeX).  

2. Implement the following identification algorithms:  
- ID: identifies causal effects P(y | do(x)) in semi-Markovian models.  
- IDC: handles conditional identification queries P(y | do(x), z).  
- ID*: identifies conditional causal effects P(y | x, do(z)) from a mix of observations and interventions.
- σ-ID: identification from a combination of observational and experimental distributions.

References: 
- ID: Shpitser, I. and Pearl, J. (2006). Identification of Joint Interventional Distributions in Recursive Semi-Markovian Causal Models. AAAI-06.
- IDC: Shpitser, I. and Pearl, J. (2012). Identification of Conditional Interventional Distributions. UAI-06.
- ID*: Shpitser, I. and Pearl, J. (2008). Complete Identification Methods for the Causal Hierarchy. JMLR, 9, 1941–1979.
- σ-ID: Bareinboim, E. and Pearl, J. (2012). Causal Inference by Surrogate Experiments: z-Identifiability. UAI-12.

**Expected Time:** 350 hours  
**Difficulty Rating:** Hard  
**Potential Mentors:** Ankur Ankan, Raunak Dev
