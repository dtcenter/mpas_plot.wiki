# Simple use cases
## Plotting a single 2d variable from a single MPAS history file

This is the simplest case. In the `dataset:` section, at least one input file (`files:`) must be specified, and at least one variable (`vars:`) must be specified. The `vars:` section includes a dedicated section for each variable to plot, and each variable should have `source: native` as a subsection (later when we review derived variables this will make more sense).
```
dataset:
  files: '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/history.2025-05-14_00.00.00.nc'
  vars:
    t2m:
      source: native
plot:
  filename: 'global_data/{var}_lev{lev}_{date}_{time}.png'
  title:
    text: 'Plot of {varln}, level {lev} for MPAS forecast, {date} {time}'
```

## Plotting from an MPAS diag file

MPAS diag files introduce slightly more complexity; because diag files do not contain all the necessary native grid data, we need to read that grid data from a file that contains it. Here we use the input grid file we used to create the MPAS domain, but often MPAS history files can be used as well.

```
  files: '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/diag.2025-05-14_00.00.00.nc'
  gridfile: '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/x1.40962.init.nc'
  vars:
    mslp:
      source: native
plot:
  filename: 'global_data/{var}_lev{lev}_{date}_{time}.png'
  title:
    text: 'Plot of {varln}, level {lev} for MPAS forecast, {date} {time}'
```

Note the various bracket `{}` keywords used for the output filename and plot title; these are described in more detail in `default_options.yaml`


## Plotting data from multiple MPAS files

This utility can plot data from multiple MPAS files simultaneously. This can be done by either providing a list of files, or wildcard pattern matching.

Here we are plotting a 3d variable 