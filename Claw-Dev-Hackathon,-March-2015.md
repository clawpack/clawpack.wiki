## Clawpack Developers Meeting and Sprints 
## Thursday, March 19, 2015
### University of Utah -- Leroy Cowels Building (LCB), Room 218

[Map of Building](http://depts.washington.edu/clawpack/CowelsBuilding.png)

[Bus from Salt Palace](https://www.google.com/maps/dir/Salt+Palace+Convention+Center,+South+West+Temple,+Salt+Lake+City,+UT/Presidents+Cir,+Salt+Lake+City,+UT+84112/@40.768695,-111.8922282,14z/data=!3m1!4b1!4m17!4m16!1m5!1m1!1s0x8752f50674b2cb45:0x8825a80f25bb4f38!2m2!1d-111.894173!2d40.767211!1m5!1m1!1s0x87525f8c07fc6ffd:0xe5f9dcc93ac7c4d!2m2!1d-111.8504006!2d40.765479!2m2!7e2!8j1426750920!3e3)

The session will run roughly from 9:00am to 5:00pm.  

This hackathon will take place following the [SIAM CSE Conference](http://www.siam.org/meetings/cse15/index.php).  If you're at the conference, don't miss the [Clawpack Minisymposterium](http://meetings.siam.org/sess/dsp_programsess.cfm?SESSIONCODE=20422).

Some of us may also be around on Friday, March 20, continuing to hack in a coffee shop or elsewhere. 

### Notes:

https://github.com/clawpack/clawpack/wiki/Notes-from-Claw-Dev-March-2015

### Schedule:

Set some specific times for discussions that several people might want to participate in...

- 9:00 General discussion and planning the day

- 10:30 Visualization.  3D viz, refactoring VisClaw.
  Postprocessing, analysis, parameter sweeps, Pandas.

- 11:30 Installation:  CEP #6, CEP #7, griddle.

- 1:00 Riemann solvers
  - Pointwise solvers.  See possible mini-projects below.
  - Changes to interface?  See CEPs below.

- 1:30 Third order methods

- 1:30 Time stepping


- 4:00 Release 5.3.0 and paper

### Possible Topics:

- Visualization: [visclaw issues](https://github.com/clawpack/visclaw/issues), [griddle](https://github.com/ketch/griddle), yt for 3d, etc.  [Paraview](http://www.paraview.org/python) should be considered further.
  
- Riemann solvers: Further discussion of the [enhancement proposals](https://github.com/clawpack/clawpack/wiki/Enhancement-Proposals)

- IPython notebook tools and Riemann solver notebooks

- Proposal to separate the guts of geometry, solution/state, IO, and plotting as an independent package, possibly outside the Clawpack namespace:

![](https://dl.dropbox.com/u/656693/griddle_structure.png)

- Installation issues: Library vs. source code, `pip install`, `-e` option, path problems, relocatable install, 

- CEP discussions
   - CEP #1: [Develop pointwise Riemann solvers](https://github.com/clawpack/riemann/issues/87)
   - CEP #2: [Change Output File Naming Convention](https://github.com/clawpack/clawpack/issues/51)
   - CEP #3: [Add `rp_data` derived type to Riemann solver function interface](https://github.com/clawpack/riemann/issues/92)
   - CEP #4: [Place all Riemann solvers in Fortran 90 modules](https://github.com/clawpack/riemann/issues/89)
   - CEP #5: [Add `geometry` to Riemann solver function interface](https://github.com/clawpack/riemann/issues/88)
   - CEP #6: [Install all Python code to site-packages](cep6)
   - CEP #7: [Run-Time and Compile-Time Option Handling for Fortran Code](CEP7)
   - CEP #8: [Create a Controller to Manage I/O for All Packages](CEP8)
   - CEP #9: [Create pure-Python library for geometry, state, I/O, and vis outside of Clawpack](CEP9)

- Identify documentation deficiencies
- Clawpack paper 

### Mini-projects that people might want to tackle...

- Pointwise Riemann solvers: Two or three Riemann solvers have been converted to pointwise form.  Using these as a model, convert others.
- Develop a notebook template for quickly testing a Riemann solver.
- The [rjleveque/3d_slices](https://github.com/rjleveque/amrclaw/tree/3d_slices) branch of `amrclaw` contains the first pass for 3d output of 2d slices (rather than the full 3d data set) so it can be viewed with 2d `visclaw` tools.  See `$CLAW/amrclaw/dev/advection_3d_inflow/README.txt` on that branch for more details and suggestions for improvement.
- Explore state of [mplot3d](http://matplotlib.org/gallery.html#mplot3d) tools for plotting surfaces, e.g. for tsunami surface + topography as in [this animation](http://depts.washington.edu/clawpack/links/nthmp-benchmarks/monai-valley/movie/monai-1.html)
- Explore vtk output format and write code to output from PyClaw, AMRClaw, etc.  (ForestClaw and PetClaw have this capability.)

## Please suggest more topics or mini-projects!

### Google Earth Visualization 
Here is a sample of the current state of our visualization project [GeoClaw in GoogleEarth](http://math.boisestate.edu/~calhoun/visclaw/GoogleEarth/)
- I have a list of several short projects (less than 10 lines of code!) for our Google Earth project on visualizing GeoClaw output.  For example : 
1.  Setting up something so the user can specify a time of an event (either in UTC or local time) and pass that to Google Earth so it shows up correctly in the time slider.  
2.  Fix color map to more closely match the Google Earth colors
3.  Add a legend
4.  See more issues on the Clawpack page : [Issues 125](https://github.com/clawpack/visclaw/issues/125) to 
[Issues 136](https://github.com/clawpack/visclaw/issues/136)