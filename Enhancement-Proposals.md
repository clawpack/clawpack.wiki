This page serves to index Clawpack Enhancement Proposals (CEPs) to guide Clawpack development. Developers are encouraged to author CEPs for any development in Clawpack that the community needs to discuss before code is written. Currently, our protocol for CEPs is relatively simple.

The CEP author should:

1. Create a new wiki page with the title "CEP N: Title" where "N" is the next consecutive CEP number and "Title" is an appropriate title for the CEP.
2. Link to that wiki page from this page.
3. Create a GitHub issue for the CEP.  The issue can be in the clawpack/clawpack repo or a submodule, as appropriate.
3. Notify claw-dev that you have created the CEP and inform them that discussion is taking place
   on this issue (provide links to the CEP and issue).
5. Discussion should continue until consensus is reached.
6. At that point, a pull request or issue should be opened to track the actual implementation.
7. The CEP wiki page should be updated with information about the discussion and implementation.

Each CEP should have a table/area at the top with the following information:

<table>
<tr><td> Status </td><td> Active | Accepted | Rejected | Implemented </td></tr>
<tr><td> Author </td><td> Full Name &lt;full.name@gmail.com&gt;</td></tr>
<tr><td> Created </td><td> April 6, 2013</td></tr>
<tr><td> Updated </td><td> April 26, 2013</td></tr>
<tr><td> Discussion </td><td> link to the issue where the CEP is being discussed </td></tr>
<tr><td> Implementation </td><td> link to the PR </td></tr>
</table>

The status options mean:
- *Active*: The proposal is being debated
- *Accepted*: The proposal has been accepted but has not yet been implemented/merged
- *Rejected*: The proposal will not be implemented
- *Implemented*: A pull request implementing the proposal has been merged into the master branch

- CEP #1: [Develop pointwise Riemann solvers](https://github.com/clawpack/riemann/issues/87) -- Implemented
- CEP #2: [Change Output File Naming Convention](CEP2) -- Accepted
- CEP #3: [Add `rp_data` derived type to Riemann solver function interface](https://github.com/clawpack/riemann/issues/92)
- CEP #4: [Place all Riemann solvers in Fortran 90 modules](https://github.com/clawpack/riemann/issues/89)
- CEP #5: [Add `geometry` to Riemann solver function interface](https://github.com/clawpack/riemann/issues/88)
- CEP #6: [Install all Python code to site-packages](cep6) -- Implemented
- CEP #7: [Run-Time and Compile-Time Option Handling for Fortran Code](CEP7) -- Accepted
- CEP #8: [Create a Controller to Manage I/O for All Packages](CEP8) -- Active
- CEP #9: [Create pure-Python library for geometry, state, I/O, and vis outside of Clawpack](CEP9) -- Accepted