# Motivation

The basic parts of PyClaw (geometry, state, solution, IO) represent a useful component that is not inherently tied to finite volume methods or hyperbolic conservation laws.  VisClaw seems to belong with these as part of a package focused on representing time-dependent data on collections of structured, mapped grids.  It is proposed that we extract all these pieces into a separate, pure-python module.  It may make sense for this module (I'm calling it "Griddle" for the moment, though I'd welcome a better name) to live outside the Clawpack namespace (though it could be convenient to put it under the Clawpack Github organization anyway).  Some advantages of this are:

- Griddle may be useful to people who do not use Clawpack.
- Griddle would not require a Fortran compiler, and would not require compilation of PyClaw or Riemann code at install.  Thus GeoClaw and AMRClaw installation would not require the compilation of PyClaw solvers.
- It would be easier to avoid unnecessary coupling between the underlying data structures and the solvers, which would hopefully make both of them easier to maintain.
# Specification

# Questions