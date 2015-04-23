# TESTS
I want to have tests for every function!

## Completed
* test_sdr.py, active_subspaces.sdr (4/21/15)
* test_base.py, active_subspaces.base (4/19/15)
* test_as_optimizers.py, active_subspaces.as_optimizers (4/19/15)
* test_as_integrals.py, active_subspaces.as_integrals (4/19/15)
* test_as_response_surfaces.py, active_subspaces.as_response_surfaces (4/19/15)
* test_domains.py, active_subspaces.domains (4/18/15)
* test_subspaces.py, active_subspaces.subspaces (4/18/15)
* test_qp_solver.py, active_subspaces.utils.qp_solver (4/18/15)
* test_utils.py, active_subspaces.utils.utils (4/17/15)
* test_plotters.py, active_subspaces.utils.plotters (4/17/15)
* test_simrunners.py, active_subspaces.utils.simrunners (3/31/15)
* test_designs.py, active_subspaces.utils.designs (3/29/15)
* test_gradients.py, active_subspaces.gradients (3/29/15)
* test_response_surfaces.py, active_subspaces.utils.response_surfaces (3/10/15)
* test_quadrature.py, active_subspaces.utils.quadrature (3/8/15)

## LES' VISIT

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

**Tutorials (REDO)**
* 10-d quadratic on hypercube, 1-d active subspace response surface and integration
* 10-d quadratic on hypercube, 2-d active subspace response surface and integration
* 10-d quadratic on hypercube, 2-d active subspace optimization on zonotope 
* Quick check with given data, simple response surface