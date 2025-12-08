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
<img width="1200" alt="t2m_lev0_2025-05-14_00:00:00" src="https://github.com/user-attachments/assets/8b57fbe4-69df-4386-bd64-d18b89f34c90" />

## Plotting from an MPAS diag file

MPAS diag files introduce slightly more complexity; because diag files do not contain all the necessary native grid data, we need to read that grid data from a file that contains it. Here we use the input grid file we used to create the MPAS domain, but often MPAS history files can be used as well.

```
dataset:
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
<img width="1200" alt="mslp_lev0_2025-05-14_00:00:00" src="https://github.com/user-attachments/assets/47475e7a-221b-4cf2-8b17-e830746c9e14" />

Note the various bracket `{}` keywords used for the output filename and plot title; these are described in more detail in `default_options.yaml`


## Plotting data from multiple MPAS files

This utility can plot data from multiple MPAS files simultaneously. This can be done by either providing a list of files, or wildcard pattern matching.

```
dataset:
  files:
    - '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/history.2025-05-14_00.00.00.nc'
    - '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/history.2025-05-14_06.00.00.nc'
    - '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/history.2025-05-14_12.00.00.nc'
    - '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/history.2025-05-14_18.00.00.nc'
  gridfile: '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/x1.40962.init.nc'
  vars:
    u_pv:
      source: native
plot:
  filename: 'global_data/{var}_lev{lev}_{date}_{time}.png'
  title:
    text: 'Plot of {varln}, level {lev} for MPAS forecast, {date} {time}'
```
<img width="300" alt="u_pv_lev0_2025-05-14_00:00:00" src="https://github.com/user-attachments/assets/2182e356-54d9-45df-ac97-94f8c53f993a" />
<img width="300" alt="u_pv_lev0_2025-05-14_06:00:00" src="https://github.com/user-attachments/assets/5d66a488-5ce8-421f-ba64-6fd9d94ec38b" />
<img width="300" alt="u_pv_lev0_2025-05-14_12:00:00" src="https://github.com/user-attachments/assets/bd852ec3-4cfc-43e3-b652-4e08425b201d" />
<img width="300" alt="u_pv_lev0_2025-05-14_18:00:00" src="https://github.com/user-attachments/assets/eefd1351-179e-4055-9dce-32b9de02403c" />

Next we will plot a 3d variable `relhum` ("Relative Humidity"). By default, all vertical levels of a 3d variable will be plotted, so this results in 220 plots (55 vertical levels times 4 time steps).

```
dataset:
  files: '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/history.2025-05-14_*.nc'
  gridfile: '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/x1.40962.init.nc'
  vars:
    relhum:
      source: native
plot:
  filename: 'global_data/{var}_lev{lev}_{date}_{time}.png'
  title:
    text: 'Plot of {varln}, level {lev} for MPAS forecast, {date} {time}'
```
Level 0:

<img width="300" alt="relhum_lev0_2025-05-14_00:00:00" src="https://github.com/user-attachments/assets/6f187fab-8553-4f3e-91f6-afb585bf7dc7" />
<img width="300" alt="relhum_lev0_2025-05-14_06:00:00" src="https://github.com/user-attachments/assets/7471d062-6e22-4753-9108-56a38a3ea183" />
<img width="300" alt="relhum_lev0_2025-05-14_12:00:00" src="https://github.com/user-attachments/assets/34bcfeb2-7364-4711-ab60-f7a23470c040" />
<img width="300" alt="relhum_lev0_2025-05-14_18:00:00" src="https://github.com/user-attachments/assets/df2343e3-b672-40da-ac20-1a00d16108ca" />

Level 10:

<img width="300" alt="relhum_lev10_2025-05-14_00:00:00" src="https://github.com/user-attachments/assets/ae39571b-2adb-4697-9c48-5297d9753ddb" />
<img width="300" alt="relhum_lev10_2025-05-14_06:00:00" src="https://github.com/user-attachments/assets/8a7d7ba3-a237-417d-8138-a75e5c71b1d7" />
<img width="300" alt="relhum_lev10_2025-05-14_12:00:00" src="https://github.com/user-attachments/assets/de8cdea5-c647-4da5-817b-048c3b04b279" />
<img width="300" alt="relhum_lev10_2025-05-14_18:00:00" src="https://github.com/user-attachments/assets/26c4cef6-d27d-4a6a-8567-41e83970a516" />

Level 50:

<img width="300" alt="relhum_lev50_2025-05-14_00:00:00" src="https://github.com/user-attachments/assets/d6f843ca-d581-46c1-8716-e9f98e4f91cb" />
<img width="300" alt="relhum_lev50_2025-05-14_06:00:00" src="https://github.com/user-attachments/assets/7e783212-a78f-4182-a476-011dc4975f43" />
<img width="300" alt="relhum_lev50_2025-05-14_12:00:00" src="https://github.com/user-attachments/assets/5085e392-ff73-444d-a74c-ebc03b45de50" />
<img width="300" alt="relhum_lev50_2025-05-14_18:00:00" src="https://github.com/user-attachments/assets/aeab4b0c-b907-4d75-af35-c7fc8ff35e5e" />


When making large numbers of plots, it's highly recommended you take advantage of `plot_mpas`'s parallel capability through Python's multiprocessing:

`python plot_mpas_netcdf.py -p 16`

## Controlling plot dimensions and quality


# Plotting different vertical levels

## Plotting a subset of all vertical levels

If the user only wishes to plot a single vertical level, or some subset of the vertical levels, this can be done with the `lev:` setting:

```
dataset:
  files: '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/history.2025-05-08_00.00.00.nc'
  gridfile: '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/x1.40962.init.nc'
  vars:
    vorticity:
      source: native
      lev:
        - 0
        - 1
        - 2
        - 3
    qv:
      source: native
      lev:
        - 10
    surface_pressure:
      source: native
```

Note that all dimensions are zero-indexed, typically bottom-up, so level "10" is actually the 11th vertical level from the bottom. 

## Variables with non-standard vertical levels

By default, `mpas_plot` will attempt to plot all vertical levels by referencing the dimension `nVertLevels`, which is the standard MPAS variable name for vertical levels for atmospheric 3-dimensional variables. However, some variables typically have different sets of dimensions, such as vertical velocity or soil levels, which results in a plotting error:

```
$ python plot_mpas_netcdf.py
INFO     Loading user config settings
INFO     Loading data from netcdf files
INFO     Setting up plot tasks
INFO     Submitting to starmap
INFO     Starting plotit() for var='w', lev=0
CRITICAL Expected a 1D DataArray over 'n_face', but got 2 dimensions: ('n_face', 'nVertLevelsP1')
...
...
ERROR    PlotError:
ERROR    Variable w may not have standard vertical levels (nVertLevels):
dimensions=('n_face', 'nVertLevelsP1')
Check documentation for how to handle variables with non-standard vertical levels
```

To avoid this error, you can specify the vertical coordinate (found in "dimensions" printed in the error message) in this way:

```
dataset:
  files: '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/history.2025-05-08_00.00.00.nc'
  vars:
    w:
      source: native
      lev:
        - 0
      vertcoord: nVertLevelsP1
```
# Projection settings
By default `mpas_plot` will plot all the data from the MPAS file(s), either a full global projection for global data or the regional domain for limited area MPAS, using the default "Plate Carée" projection, which is a lat-lon projection.

## Plotting subdomains
 To plot a specific subdomain, you can use the `latrange` and `lonrange` settings under `projection:`

```
dataset:
  files: '/glade/work/kavulich/MPAS/plotting/hires_data/diag.2020-08-10_06.00.00.nc'
  gridfile: /glade/work/kavulich/MPAS/plotting/hires_data/history.2020-08-10_00.00.00.nc
  vars:
    vorticity_925hPa:
      source: native
      plot:
        colormap: PuOr
plot:
  filename: 'hires_data/{var}_{date}_{time}.png'
  title:
    text: 'Plot of {varln} for MPAS forecast, {date} {time}'
  boundaries:
    detail: 2
    scale: '10m'
    color: ['k','gray','lightgray']
    linewidth: [1,0.5,0.2]
  projection:
    projection: PlateCarree
    latrange:
      - 35
      - 40
    lonrange:
      - -95
      - -85
```
<img width="1200" alt="vorticity_925hPa_2020-08-10_06:00:00-0" src="https://github.com/user-attachments/assets/ab9b4aa6-5aca-4d24-8d95-e29f5ace6089" />


Note that with this regional domain, we have specified a plotting region that extends outside of the domain; in this case the script will simply plot no data.


You can plot different subdomains for different variables if desired:

```
dataset:
  files: '/glade/work/kavulich/MPAS/plotting/hires_data/diag.2020-08-10_06.00.00.nc'
  gridfile: /glade/work/kavulich/MPAS/plotting/hires_data/history.2020-08-10_00.00.00.nc
  vars:
    temperature_925hPa:
      source: native
      plot:
        colormap: jet
        projection:
          latrange:
            - 38
            - 43
          lonrange:
            - -95
            - -90
    dewpoint_925hPa:
      source: native
      plot:
        colormap: YlGn
        projection:
          latrange:
            - 40
            - 45
          lonrange:
            - -90
            - -85
plot:
  filename: 'hires_data/{var}_{date}_{time}.png'
  title:
    text: 'Plot of {varln} for MPAS forecast, {date} {time}'
  boundaries:
    detail: 2
    scale: '10m'
    color: ['k','gray','lightgray']
    linewidth: [1,0.5,0.2]
  lakes:
    enable: True
    scale: '10m'
    color: 'lightblue'
  dpi: 200
  figheight: 3
  figwidth: 6
```
<img width="600" alt="dewpoint_925hPa_2020-08-10_06:00:00-3" src="https://github.com/user-attachments/assets/d3b488a0-a374-482c-b450-0d17fc88ddad" />
<img width="600" alt="temperature_925hPa_2020-08-10_06:00:00-3" src="https://github.com/user-attachments/assets/a3ecb4f9-b326-46c7-8fc3-b73dac7f043d" />


# Using custom colormaps
`mpas_plot` supports all matplotlib colormaps [listed on this page](https://matplotlib.org/stable/gallery/color/colormap_reference.html), but also allows users to specify custom colormaps. One built-in custom colormap (defined in `colormaps/radar_refl.yaml`) is for radar reflectivity output:

```
dataset:
  files: '/glade/work/kavulich/MPAS/plotting/hires_data/diag.2020-08-10_06.00.00.nc'
  gridfile: /glade/work/kavulich/MPAS/plotting/hires_data/history.2020-08-10_00.00.00.nc
  vars:
    refl10cm_1km:
      source: native
      plot:
        colormap: radar_refl
        dpi: 600
        lakes:
          scale: '10m'
          enable: True
          color: 'lightblue'
plot:
  filename: 'hires_data/{var}_{date}_{time}.png'
  title:
    text: 'Plot of {varln} for MPAS forecast, {date} {time}'
  boundaries:
    detail: 2
    scale: '10m'
    color: ['k','gray','lightgray']
    linewidth: [1,0.5,0.2]
```
<img width="1200" alt="refl10cm_1km_2020-08-10_06:00:00" src="https://github.com/user-attachments/assets/226a9e84-6cbf-45c0-98dd-8b98d7fa5ce0" />


This is a higher resolution domain, so we will plot county and state boundaries in addition to the default country boundaries, as well as lake outlines.

If we view the colormap file `colormaps/radar_refl.yaml`, we can see that it also specifies some specific settings aside from the colorbar that allow it to fully imitate traditional radar displays:

```
vmin: 5
vmax: 75
plot_under: False
colors:
 - "#9C9C9C"
 - "#767676"
 - "#AAAAFF"
 - "#8C8CEE"
 - "#7070C9"
 - "#00FB90"
 - "#00BB00"
 - "#FFFF70"
 - "#D0D060"
 - "#FF6060"
 - "#DA0000"
 - "#AE0000"
 - "#0000FF"
 - "#FFFFFF"
 - "#E700FF"
```

The settings `vmin` and `vmax` specify the minimum and maximum values for the specific color mapping, and `plot_under: False` specifies that values less than `vmin` should not be plotted.

# Calculating derived variables

`mpas_plot` provides the capability to calculate derived variables on the MPAS native grid. These simple functions take advantage of UxArray's capabilities to do matrix operations on the native grid (at least, those matrix operations that do not require a structured grid). These variables can be derived using pre-defined functions in `custom_functions.py`; users can define their own functions in this file if they wish.

## diff_prev_timestep

`diff_prev_timestep` is a function that will take a given field and calculate the difference between that field and the values from the previous timestep (assuming the user has provided multiple timesteps of input).

```
dataset:
  files: '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/history.2025-05-14_*.nc'
  vars:
    delta_rainnc:
      source: derived
      function: diff_prev_timestep
      inputs:
        - "rainnc"
      attrs:
        long_name: "6-hour total grid-scale precipitation"
        units: "mm"
      vmax: 300
```
<img width="300"  alt="delta_rainnc_lev0_2025-05-14_00:00:00" src="https://github.com/user-attachments/assets/a5799f71-7217-434c-911e-e25763c316e9" />
<img width="300"  alt="delta_rainnc_lev0_2025-05-14_06:00:00" src="https://github.com/user-attachments/assets/dca7759f-9558-42ca-a2e8-75140f4f6e1e" />
<img width="300"  alt="delta_rainnc_lev0_2025-05-14_12:00:00" src="https://github.com/user-attachments/assets/cfc9f7dc-3812-4121-aa81-533a5ece32de" />
<img width="300"  alt="delta_rainnc_lev0_2025-05-14_18:00:00" src="https://github.com/user-attachments/assets/db1d3ec7-e3a4-486a-b7df-42a1f5b1beb8" />

In another example, we specify a different colormap that better illustrates the changes of a non-monotonic field like temperature. This is a higher resolution domain, so we will plot county and state boundaries in addition to the default country boundaries. We also specify `vmin` and `vmax` so that the color scale remains consistent across all plots.

```
dataset:
  files: '/glade/work/kavulich/MPAS/plotting/hires_data/diag.2020-08-10_0[0-6].00.00.nc'
  gridfile: /glade/work/kavulich/MPAS/plotting/hires_data/history.2020-08-10_00.00.00.nc
  vars:
    delta_t2m:
      source: derived
      function: diff_prev_timestep
      inputs:
        - "t2m"
      attrs:
        long_name: "1-hour change in 2m temperature"
        units: "K"
      plot:
        colormap: seismic
        vmin: -10
        vmax: 10
plot:
  filename: 'hires_data/{var}_{date}_{time}.png'
  title:
    text: 'Plot of {varln} for MPAS forecast, {date} {time}'
  boundaries:
    detail: 2
    scale: '10m'
    color: ['k','gray','lightgray']
    linewidth: [1,0.5,0.2]
```
<img width="1200"  alt="delta_t2m_2020-08-10_01:00:00" src="https://github.com/user-attachments/assets/c6fbc099-8a57-430d-bf7c-f5359e844902" />

<img width="300"  alt="delta_t2m_2020-08-10_02:00:00" src="https://github.com/user-attachments/assets/b29f0135-72ec-4500-84db-7848e0cacd03" />
<img width="300"  alt="delta_t2m_2020-08-10_03:00:00" src="https://github.com/user-attachments/assets/1d10ebed-d3d5-49cb-86f0-28a2824960f3" />
<img width="300"  alt="delta_t2m_2020-08-10_04:00:00" src="https://github.com/user-attachments/assets/12c18826-e589-429d-b64c-ba1a1d1ee2e9" />
<img width="300"  alt="delta_t2m_2020-08-10_05:00:00" src="https://github.com/user-attachments/assets/a9da8d49-b592-4167-8225-a2bbd567d3aa" />
<img width="300"  alt="delta_t2m_2020-08-10_06:00:00" src="https://github.com/user-attachments/assets/aa5cf2d0-0d71-4a19-b71c-2856b668abba" />


### Limitations
There are limitations that need to be kept in mind when using these custom functions. Notice that here we have to provide our own file attributes such as `long_name` and `units` if we want them to display properly in filenames and titles. This is because this is a generic function that has no knowledge of what quantities it is deriving, it just knows that it is calculating the difference of values at one timestep from another.

Note also that because the script relies on the files passed in by the user, its assumes that these files, when sorted alphanumerically, are from a single forecast. The script has no knowledge of files that are not passed in, so you must pass in multiple files in order to see appropriate results (the first time step of this derived variable will always be undefined/a blank plot, as seen above). The script also has no knowledge of the time delta between timesteps; in the above examples we have a forecasts with 6-hour and 1-hour output intervals respectively, so that is reflected in the `long_name` field we specified.

## More examples

### Vertical max/min of a 3d-field

The functions `vert_max` and `vert_min` are provided for plotting the vertical max/min respectively of a 3d field:

```
dataset:
  files: '/glade/work/kavulich/MPAS/tutorial/120km_global/rundir/history.2025-05-08_00.00.00.nc'
  vars:
    vert_max_meridional:
      source: derived
      function: vert_max
      inputs:
        - "uReconstructMeridional"
      attrs:
        long_name: "Maximum meridional wind speed across full depth of atmosphere"
        units: "m/s"
    vert_min_meridional:
      source: derived
      function: vert_min
      inputs:
        - "uReconstructMeridional"
      attrs:
        long_name: "Minimum meridional wind speed across full depth of atmosphere"
        units: "m/s"
plot:
  filename: 'vertmax/{var}_{date}_{time}.png'
  title:
    text: 'Plot of {varln}, for MPAS forecast, {date} {time}'
  boundaries:
    detail: 0
    scale: '10m'
    color: 'k'
    linewidth: 0.5
  coastlines:
    scale: '10m'
    color: 'k'
    linewidth: 0.2
  colorbar:
    orientation: horizontal
    label: 'Units: {units}'
  colormap: "PiYG"
  dpi: 300
  figwidth: 5
  vmin: -50
  vmax: 50
```
<img width="600" alt="vert_max_meridional_2025-05-08_00:00:00" src="https://github.com/user-attachments/assets/e08b313b-2ff6-4ee4-81a6-195e49b4408a" />
<img width="600" alt="vert_min_meridional_2025-05-08_00:00:00" src="https://github.com/user-attachments/assets/0896c933-bd26-4a23-a34c-6c33c361e566" />


