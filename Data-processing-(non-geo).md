# `e_data` processes (experimental) data
Module name: `pydroscape.e_data`

Requirements: `osgeo`, `numpy`, `pandas` (optional)

Recommended usage: `import pydroscape.e_data as psd`
***
Table of Contents<br/>

[Description](#descd)<br/>
[Routines](#routd)<br/>
[Example](#expld)
***
## <a name="descd"></a>Description 
Processes raw data from data loggers such as discharge, flow depth or weight measurements with the capacity to transform Voltage records to dimensional (e.g., metric) output with linear functions.
_Note: The coding conventions of `e_data` slightly differ from other functions (e.g., variables and functions are partially written in CamelCase rather than in lowercase)._

## <a name="routd"></a>Routines
`e_data` contains the `Launcher` class with the following routines:

|FUNCTION| Description   |
|:-----------|:--------------|
|``||


`psd.Launcher` uses global variables that may be modified to tailor the functions to the input data (rasters). The following table lists these variables (`psd.Launcher.VARIABLE`).

|VARIABLE| Explanation|
|:-----------|:--------------|
|`ONE`||

 
## <a name="expld"></a>Usage (example)

```python
import pydroscape.e_data as psd


```
A full example for calculating raster statistics and the correlation between two rasters is provided with the application [examples][3].

[3]: https://github.com/sschwindt/pydroscape/tree/master/examples/correlate_rasters.py