<table>
<tr><td> Status </td><td> Active </td></tr>
<tr><td> Author </td><td> David Ketcheson &lt;dketch@gmail.com&gt;</td></tr>
<tr><td> Created </td><td> Nov. 4, 2014</td></tr>
<tr><td> Updated </td><td> March 19, 2015</td></tr>
<tr><td> Discussion </td><td> <a href="https://github.com/clawpack/riemann/issues/89"> Riemann #89 </a></td></tr>
<tr><td> Implementation </td><td>  </td></tr>
</table>

>Note: see https://github.com/clawpack/clawpack/issues/3
and long discussion at https://groups.google.com/forum/?hl=en#!topic/claw-dev/7G67NxwzxsE.

# Motivation
Modules have a number of generic advantages.  Additionally, organizing Riemann solvers into modules will allow module data (things like num_waves, num_eqn, indices of fields, etc.) to belong to the Riemann solver .  A user would not then need to specify these values in the problem definition; only the Riemann solver itself would need to be specified.

This requires giving the user control of main in the Fortran codes, so that a module can be selected there.

# Specification

An example Riemann solver module would be defined as follows:

```fortran
module rp1_acoustics
    
     implicit none

    real(kind=8) :: rho, bulk
    integer, parameter :: num_eqn = 2
    integer, parameter :: num_waves = 2
    integer, parameter :: ipressure = 1, ivelocity = 2

...

end module rp1_acoustics
```

# Questions

- Should normal and transverse Riemann solvers be put together in a single module?

# Backward compatibility
