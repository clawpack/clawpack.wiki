# Parallel Plotting in VisClaw

<table>
<tr><td> Status </td><td> Active </td></tr>
<tr><td> Author </td><td> Kyle Mandli &lt;kyle.mandli@gmail.com&gt;</td></tr>
<tr><td> Created </td><td> Dec. 22, 2015</td></tr>
<tr><td> Updated </td><td> Dec. 22, 2015</td></tr>
<tr><td> Discussion </td><td> <a href="https://github.com/clawpack/visclaw/issues/171"> VisClaw #171</a> </td></tr>
<tr><td> Implementation </td><td> <a href=https://github.com/clawpack/visclaw/pull/170> VisClaw #170 </a></td></tr>
</table>

## Motivation
Plotting can take a very long time, especially in AMR runs with patch counts upwards of 1000.  We want to add basic parallel capabilities to VisClaw so that a the frames can be split up among a specified number of client processes.

## Specification
Want to be able to set a `plotdata` attribute `parallel` that will cause the plotting to use a specified number of processes `num_procs`.

## Reference implementation
A basic working example is in the PR <a href=https://github.com/clawpack/visclaw/pull/170> VisClaw #170 </a> but it still needs work.

## Backwards compatibility issues
This will be fully backward-compatible.