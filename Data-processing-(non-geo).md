# `e_data` processes (experimental) data
Module name: `pydroscape.e_data`

Requirements: `numpy`, `pandas` (optional)

Recommended usage: `import pydroscape.e_data as psd`
***
Table of Contents<br/>

[Description](#descd)<br/>
[Routines](#routd)<br/>
[Example](#expld)
[Extended descriptions](#descextd)
***
## <a name="descd"></a>Description 
Processes raw data from data loggers such as discharge, flow depth or weight measurements with the capacity to transform Voltage records to dimensional (e.g., metric) output with linear functions.

_Note: The coding conventions of `e_data` slightly differ from other functions (e.g., variables and functions are partially written in CamelCase rather than in lowercase). Moreover, `e_data` does not write logfiles and prints calculation progress in the command window only._

The `e_data` functions are the result of a multitude of data from an experimental data-based [Ph.D. thesis][1]. A multitude of data sources such as wireless digital scales, ultrasonic probes, and pump discharge loggers produced data of different natures (Volt, l/s) at different moments and `e_data` was created to normalize these data into S.I. metric scales and measurements per second.

For example, raw pump discharge was recorded in l/s starting at a certain time and only every three to four seconds. At the same time, flow depths resulted from water surface elevation measurements (time of flight in Volt substracted from reference signals) with 10 to 100 measurements per second and at certain moments only. For coherent data analyses, `e_data` was established to synchronize both discharge and flow depth in user-defined time steps and to convert the original units into m³/s and m, respectively.


## <a name="routd"></a>Routines
`e_data` contains the `Launcher` class with the following routines:

|FUNCTION| Description   |
|:-----------|:--------------|
|``||


`psd.Launcher` uses global variables that may be modified to tailor the functions to the input data (rasters). The following table lists these variables (`psd.Launcher.VARIABLE`).

|VARIABLE| Explanation|
|:-----------|:--------------|
|`ONE`||


The functions and variables are contained in _pydroscape/e\_data/_ with the following organization:
|FILE| Description   | 
|:-----------|:--------------|                          
|  *d\_utilities.py* | package with functions called at different levels in the code|
|*d\_compute.py * |  inheriting computation classes from *d\_manipulate.py * and *d\_hydraulics.py *|
|*d\_hydraulics.py * |hydraulic parameter calculation such as the Froude number|
|*d\_manipulta.py * |raw data manipulation (processing) functions|
|*d\_create\_meta\_data.py * |creation of Meta Data files|
| *d\_launchrer.py * |call this functions to work with the code|
|*d\_read\_data.py * | reads the Meta Data files and reads data in the datafiles into numpy arrays|
|.cache |contains temporary user settings |     
 
## <a name="expld"></a>Usage (example)
In the `e_data` syntax, information on the file system, data files and experiment parameters, as well as the description of the target output file layout is called *Meta Data*. These Meta Data are stored in one or more Meta Data files called $MetaData[\ldots].inp$. 

**MetaData files** end on _\*.inp_ and contains about the file system directories, file names of the data to be analysed and information about the computation methods. Thus, the at least one meta data file called "MetaData.inp" is mandatory for running `e_data`. This meta data files and more $*.inp$ files can be created calling `e_data.d_create_meta_data.MetaMaker(meta_file_directory)` (e.g., `e_data.d_create_meta_data.MetaMaker('D:/analyses_00109/')`). All _MetaData\_\_i\_\_.inp_ files can be modified at any time with any texteditor.

The meta data files also define the computation methods, which can be either *convertSolidDischarges*, *convertPumpDischarges*, *ultrasondsToMeter*, or *ultrasondsToDepth*. These methods are stored in _pydroscape/e\_data/d\_manipulate.py_.

Once launched, the code will ask for the experiment number to be analyzed. This number refers to a 5-digits experiment number (00000). 
```python
import pydroscape.e_data as psd


```
A full example for calculating raster statistics and the correlation between two rasters is provided with the application [examples][3].

            


[1]: https://infoscience.epfl.ch/record/231182
[3]: https://github.com/sschwindt/pydroscape/tree/master/examples/correlate_rasters.py