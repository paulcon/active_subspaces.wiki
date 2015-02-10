# LES' VISIT

* Do something about linear program solver. Create a generic interface with Gurobi as one implementation. (Chris, why is your software so expensive!?)
* Doc strings for pydoc `""" put things in these triple quotes """`
* Running pydoc
    `pydoc modulename`
* Generating html from pydoc
    `pydoc -w modulename`
* doctest for ensuring that examples run
` 
>>> function(inputs)
outputs
`
* test-driven dev---a test for each function we write.
* check where to put test data. for now: active_subspaces/tests/data

## Python unittest

<https://docs.python.org/2/library/unittest.html>


# TODO

* merge maps and domains

**File structure & classes**
* base.py: ActiveSubspaceModel, classes and methods for quick model development
* gradients.py: methods to compute / approximate gradients
* subspaces.py: Subspaces, include ideas for choosing number of active vars
* plotters.py: 
* domains.py: merge with maps.py first, ActiveVariableDomain, ActiveVariableMap
* respsurf.py: GaussianProcess, PolynomialRegression
* lpsolvers.py:
* gaussquad.py: rename to quadrature.py
* utils.py: SimulationRunner, GradientRunner

How do you regression test the response surfaces? Right now it seems like the gradient of the Gaussian process is off. I need to check:
* Convergence 
* Finite difference check of gradient
* Exact solutions for regression polynomials, i.e., polynomials

**Tutorials (DONE)**
* 10-d quadratic on hypercube, 1-d active subspace response surface and integration
* 10-d quadratic on hypercube, 2-d active subspace response surface and integration
* 10-d quadratic on hypercube, 2-d active subspace optimization on zonotope 
* Quick check with given data, simple response surface