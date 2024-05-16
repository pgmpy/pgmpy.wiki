Here is a list of potential mentored projects. If you are interested in working on any of these, please email me at ankurankan [at] gmail [dot] com. Additionally, there also funding opportunities we could apply for together for these projects:
1. NumFocus Small Developments Grant
2. Google Summer of Code

## Implement base classes for representing Maximal Ancestral Graphs (MAGs) and Partial Ancestral Graphs (PAGs)

Some structure learning algorithms, such as Fast Causal Infernce (FCI) outputs a PAG/MAG. Unlike Directed Acyclic Graphs(DAGs) and PDAG (Partial Directed Acyclic Graphs), PAGs and MAGs can
potentially have four different types of edges: directed (->, <-), bidirected (<->), partially directed (o->, <-o), non-directed (o-o). Currently, pgmpy internally uses networkx for representing DAGs and CPDAGs; however, networkx doesn't offer a straightforward way to represent these different types of edges. One potential way to represent all these different edge types in networkx is to specify edge attributes. For example:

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

 In this project, we would like to use this respresentation to add base classes to represent MAGs and PAGs along with some helper methods to work with them.

References
1. https://www.jmlr.org/papers/volume9/zhang08a/zhang08a.pdf
2. https://arxiv.org/pdf/1302.4983

## Make Linear Gaussian Bayesian Networks and Structural Equation Models interoperable
Theoretically, there is a significant overlap between Linear Gaussian Bayesian Networks (BNs) and Structural Equation Models (SEM), with two main differences:
1. SEMs include explicit error terms.
2. SEMs permit error correlation.

Given these similarities, Linear Gaussian BNs can be viewed as a special case of SEMs. Currently, pgmpy has separate implementations for Linear Gaussian BN and SEM. This project aims to integrate these two 
models and make them interoperable while sharing some of the current algorithm implementations. More details on exact changes still to be decided. 
