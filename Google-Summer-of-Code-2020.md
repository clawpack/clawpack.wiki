## Introduction

Clawpack (“Conservation Laws Package”) is a collection of finite volume methods for linear and nonlinear hyperbolic systems of conservation laws. Clawpack employs high-resolution Godunov-type methods with limiters in a general framework applicable to many kinds of waves.  In other words it is a eco-system of solvers for moving "stuff" from point A to point B accurately and fast.  These algorithms include ways to solve solute transport, seismic waves, tsunamis, storm surge, debris flow, traffic flow, and other phenomena.  This page contains a list of ideas for students applying to the Google Summer of Code in 2020 that apply to the Clawpack eco-system.  We are participating under the NumFOCUS umbrella so students should apply to the NumFOCUS organization.  NumFOCUS has a number of [tips for your application](https://github.com/numfocus/gsoc/blob/master/CONTRIBUTING-students.md).  Please note that you MUST apply through the NumFOCUS page on the [Google Summer of Code website](https://summerofcode.withgoogle.com/organizations/5447807656263680/).

## Project Ideas

### Better Connection to Google Earth Products for Output from GeoClaw
(possibly two projects, one to move to newer API and another to write better KML)

#### Idea

GeoClaw has some capabilities for visualizing simulations results on Google Earth (see [the documentation](http://www.clawpack.org/googleearth_plotting.html)), but some of it is hard to use and/or does not have as many features as desired.  A combination of refactoring the existing code and utilizing the unique multi-level resolutions available to visualize the flows more quickly will be the goal in this project.  We would also like to develop new tools and tutorials to enable users to make use of the new features available on [earth.google.com](https:/earth.google.com), in order to build projects based on simulation results that can be used to [tell a story](https://www.google.com/earth/outreach/learn/create-a-map-or-story-in-google-earth-web/) for a website that is available to the public and/or to emergency managers to help them better understand hazards and the areas at risk.

Possible projects:
- 
#### Difficulty

#### Required Knowledge

#### Mentors

@donnaaboise, @rjleveque, @mandli

### Build Out the YT backend for Plotting

Write a backend that would use the `yt` package rather the `matplotlib` to do visualization for all of Clawpack. The particularly difficult here is with the adaptive meshing again.

#### Difficulty

#### Required Knowledge

#### Mentors
@dketch, @rjleveque, @mandli

### Implement Griddle Framework

Update existing [griddle code](https://github.com/ketch/griddle) to work with current versions of yt, Clawpack, and matplotlib.

#### Details

- Develop plotting code for existing non-AMR examples to work with Griddle
- Develop plotting code for AMR examples to work with Griddle using yt (only)
- Write a translator to take a setplot.py and output a griddle plotting script
- Develop plotting code for AMR examples to work with Griddle using matplotlib

Optional further goals could include interfacing with more plotting packages or developing Jupyter notebook widgets for sophisticated visualization tasks.
Having a small set of representative examples as a basis for a sort of "test driven development" would be great.  We should include some from each of the Clawpack codes.

#### Difficulty

#### Required Knowledge

#### Mentors

@dketch, @mandli