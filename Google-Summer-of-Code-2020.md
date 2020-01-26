## Better Connection to Google Earth Products for Output from GeoClaw
(possibly two projects, one to move to newer API and another to write better KML)

- Mentors: Donna Calhoun, Randy LeVeque, Kyle Mandli
- Goal: GeoClaw has some capability to be visualized on Google Earth but at this point it’s hard to use and breaks often. A combination of refactoring the existing code and utilizing the unique multi-level resolutions available to visualize the flows more quickly will be the goal in this project.

## Build Out the YT backend for Plotting
- Mentors: David Ketcheson, Randy LeVeque, Kyle Mandli
- Goal: Write a backend that would use the `yt` package rather the `matplotlib` to do visualization for all of Clawpack. The particularly difficult here is with the adaptive meshing again.

## Griddle Framework

- Mentors: David Ketcheson
- Update existing [griddle code](https://github.com/ketch/griddle) to work with current versions of yt, Clawpack, and matplotlib
- Develop plotting code for existing non-AMR examples to work with Griddle
- Develop plotting code for AMR examples to work with Griddle using yt (only)
- Write a translator to take a setplot.py and output a griddle plotting script
- Develop plotting code for AMR examples to work with Griddle using matplotlib

Optional further goals could include interfacing with more plotting packages or developing Jupyter notebook widgets for sophisticated visualization tasks.
Having a small set of representative examples as a basis for a sort of "test driven development" would be great.  We should include some from each of the Clawpack codes.