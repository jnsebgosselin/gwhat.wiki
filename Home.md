Welcome to the WHAT wiki!

## Roadmap

| STATUS              |    FEATURES                                           |
|:-------------------:|-------------------------------------------------------|
| DONE (v4.1.6-beta)  | Revamp of the interface for searching weather stations in the environmental database. |
| In Progress         | WHAT documentation. |
| In Progress         | Adding the options to plot on yearly and daily time-scale, in addition to monthly time-scale |
| DONE (v4.1.6-beta)  | Estimate recharge from the MRC using the water-table fluctuation principle. |
|                     | Run a FFT on water-level time series and plot the results. |
|                     | Recharge calculation from weather and water-level time series. |
|                     | Checking if accessing daily weather data of stations located in the U.S. is possible by connecting to the NOAA database API |
|                     | Add barometric response function calculation |
|                     | Add the option to change the hydrograph page size (the option is already present in the code). |
|                     | Implementation of a tool to automatically fit water-level time series to manual measurement |
|                     | Implementation of a tool to correct break in the water-level curve due to a change in the level logger depth of installation. |
|                     | Possibility to add multiple water-level time series on a same graph |
|                     | Do quality check on weather data input |
|                     | Add a correction for the overestimation of rainy days in the fill gap procedure of missing daily weather data (see [Simolo et al., 2010](http://onlinelibrary.wiley.com/doi/10.1002/joc.1992/abstract)). |
|                     | Add a correction for the underestimation of strong precipitation events in the fill gap procedure of missing daily weather data (see [Simolo et al., 2010](http://onlinelibrary.wiley.com/doi/10.1002/joc.1992/abstract)). |
|                     | For impossible to fill daily weather data (because all neighboring stations are empty), add the option to set precipitation to 0 and to estimate Air temperature with linear interpolation |
|                     | Add a feature to merge data of weather stations with different name, but located at the same location coordinate (or very close). |
|                     | Improve statistics computation from weather data time series (see [Toews et al., 2007](http://www.sciencedirect.com/science/article/pii/S0098300407000453))
|                     | Add an option to be able to plot only the weather data, or only the water-level time-series independently from the other. |
| Done (v4.1.4-beta)  | Added an option to change the datum of the water level time-series from Ground Surface (mbgs) to See Level (masl). Water Level must still be imported in WHAT in a mbgs format however. |

## Known Issues

** There is a problem in windows in version 4.1.4-beta to save the figure for the weather normals. As a temporary workaround, remove the .pdf or .svg extension that is added at the end of the filename before saving the figure. This bug has been fixed in version 4.1.5-beta or later.

** Labels are not displayed properly if the water level tick labels have too much significant number, like 901.34 m. The label is pushed out of the frame.