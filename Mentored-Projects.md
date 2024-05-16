Here are a list of potential mentored projects. If you are interested in working on any of these please send me an email at ankurankan [at] gmail [dot] com. There also funding opportunities that I would be happy to apply together:
1. NumFocus Small Developments Grant
2. Google Summer of Code

## Implement base classes for representing Maximal Ancestral Graphs (MAGs) and Partial Ancestral Graphs (PAGs)

Some of the structure learning algorithms like Fast Causal Infernce (FCI) output a PAG/MAG. PAGs and MAGs are graphical structures that can
potentially have four different types of edges: directed (->, <-), bidirected (<->), partially directed (o->, <-o), non-directed (o-o). Currently, pgmpy uses networkx for representing graphs but networkx doesn't offer a way to represent these different tyeps of edges. 

## Make Linear Gaussian Bayesian Networks and Structural Equation Models interoperable
Theoretically, there is a significant overlap between Linear Gaussian Bayesian Networks (BNs) and Structural Equation Models (SEM). The main two differences are: 
1. SEMs have explicit error terms.
2. Error correlation is allowed in SEMs.

With this, Linear Gaussian BNs can be assumed to be a special case of SEMs. pgmpy currently has completely separate implementations of both Linear Gaussian BNs and SEM. In this project, we would like to combine these two implementations to share some of the estimation algorithms.
