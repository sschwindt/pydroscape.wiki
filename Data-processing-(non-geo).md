# `e_data` processes (experimental) data
Module name: `pydroscape.e_data`

Requirements: `numpy`, `pandas` (optional)

Recommended usage: `import pydroscape.e_data as psd`
***
Table of Contents<br/>

[Description](#descd)<br/>
[Routines](#routd)<br/>
[Usage and Example](#expld)
***
## <a name="descd"></a>Description 
Processes raw data from data loggers such as discharge, flow depth or weight measurements with the capacity to transform Voltage records to dimensional (e.g., metric) output with linear functions.

_Note: The coding conventions of `e_data` slightly differ from other functions (e.g., variables and functions are partially written in CamelCase rather than in lowercase). Moreover, `e_data` does not write logfiles and prints calculation progress in the command window only._

The `e_data` functions are the result of a multitude of data from an experimental data-based [Ph.D. thesis][1]. A multitude of data sources such as wireless digital scales, ultrasonic probes, and pump discharge loggers produced data of different natures (Volt, l/s) at different moments and `e_data` was created to normalize these data into S.I. metric scales and measurements per second.

For example, raw pump discharge was recorded in l/s starting at a certain time and only every three to four seconds. At the same time, flow depths resulted from water surface elevation measurements (time of flight in Volt substracted from reference signals) with 10 to 100 measurements per second and at certain moments only. For coherent data analyses, `e_data` was established to synchronize both discharge and flow depth in user-defined time steps and to convert the original units into m³/s and m, respectively.


## <a name="routd"></a>Routines
`e_data` contains the `Launcher` class with the following routines (`psd.Launcher.FUNCTION`):

|FUNCTION| Description   |
|:-----------|:--------------|
|`calibrate(signal_type, p1, *p2)`| Set calibration (and transformation) parameters for probe signal processing. `signal_type` is a required string argument that is either 'voltage', 'solid_q', 'scale_voltage', or 'voltage_calibration'. If `signal_type='voltage'`, `p1` and `p2` are lists with entries for a linear transformation of a Volt signal into meters: `y(in m) = p1 * x(in Volt) + p2`. If `signal_type='voltage'` is used, also `signal_type='voltage_calibration'` is required, where `p1` is a `np.array` with as many elements as the `p1` list used in `signal_type='voltage'`; `p2` is not required because `voltage_calibration` corresponds to a base rate rather than a linear transformation. If `signal_type='solid_q'`, `p1` and `p2` are floats with entries for a linear transformation of a Volt signal into kg/s. If `signal_type='scale_voltage'`, `p1` and `p2` are floats with entries for a linear transformation of a Volt signal into kg. |
|`launch(*args)`| Starts signal (data) processing with optional arguments. `args[0]` is a 5-digits string of an experiment number (e.g.,`'01809'`). `args[1]` is an integer defining the number of meta files to process. `args[2]` is a string of metafile a directory, if not yet set with `make_meta_file(...)`.|
|`make_meta_file(meta_dir)`|Invokes the creation of a meta data file in the directory `meta_dir`. The command line will prompt user inputs and automatically create a meta data file then (read more about meta data files in the paragraphs about [Usage and Example](#expld)).|


`psd.Launcher` uses global variables that may be modified to set linear transformation coefficients. The following table lists these variables (`psd.Launcher.VARIABLE`).

|VARIABLE| Explanation|
|:-----------|:--------------|
|`p1_volt`, `p2_volt`|Lists of Voltage signal linear transformation values (`y(in m) = p1[i] * x(in Volt) + p2[i]`).|
|`p1_solid_discharge`, `p2_solid_discharge`|Floats of Voltage signal linear transformation values (`y(in kg/s) = p1 * x(in Volt) + p2`).|
|`p1_scale_voltage`, `p2_scale_voltage`|Floats of Voltage signal linear transformation values (`y(in kg) = p1 * x(in Volt) + p2`).|
|`meta_directory`|String of the directory of meta data files (used in the `launch` function).|
|`no_exp`|5-digits string of experiment number (e.g., `'01809'`; used in the `launch` function).|
|`no_inp_files`|Integer of the meta data file number to be processed (e.g., `no_inp_files=3` to process 3 meta data files with the `launch` function).|

`paydroscape.e_data` calls routines and objects from files stored in the  _pydroscape/data\_processing/_ folder that contains the following files:

|FILE  | Description   | 
|:-----------|:--------------|                          
| _utilities.py_ | package with functions called at different levels in the code|
|_compute.py_ |  inheriting computation classes from _manipulate.py_ and _hydraulics.py_ |
|_hydraulics.py_ |hydraulic parameter calculation such as the Froude number|
|_manipulate.py_ |raw data manipulation (processing) functions|
|_create\_meta\_data.py_ |creation of Meta Data files|
|_launchrer.py_ |call this functions to work with the code|
|_read\_data.py_ | reads the Meta Data files and reads data in the datafiles into `numpy` arrays|
|_.cache_ |temporary folder containing user settings (appears during processing only)|     
 
## <a name="expld"></a>Usage (example)
In the `e_data` syntax, information on the file system, data files and experiment parameters, as well as the description of the target output file layout is called *Meta Data*. These Meta Data are stored in one or more Meta Data files called $MetaData[\ldots].inp$. 

**MetaData files** end on _\*.inp_ and contains about the file system directories, file names of the data to be analysed and information about the computation methods. Thus, the at least one meta data file called "MetaData.inp" is mandatory for running `e_data`. This meta data files and more $*.inp$ files can be created calling `e_data.d_create_meta_data.MetaMaker(meta_file_directory)` (e.g., `e_data.d_create_meta_data.MetaMaker('D:/analyses_00109/')`). All _MetaData\_\_i\_\_.inp_ files can be modified at any time with any texteditor.

The meta data files also define the computation methods, which can be either *convertSolidDischarges*, *convertPumpDischarges*, *ultrasondsToMeter*, or *ultrasondsToDepth*. These methods are stored in _pydroscape/e\_data/manipulate.py_.

Once launched, the code will ask for the experiment number to be analyzed. This number refers to a 5-digits experiment number (e.g., `psd.Launcher.no_exp = '00000'`). 
```python
import os
import numpy as np
import pydroscape.e_data as psd
meta_data_dir = os.getcwd() + '/sample_data/experiment_data/test_01809'
data_processor = psd.Launcher()

# create meta data file(s)
data_processor.make_meta_file(meta_data_dir)

# set (linear) transformation coefficients for (voltage) signals
p1_depth = [0.076, 0.114, 0.079, 0.078, 0.063]
p2_depth = [-0.057, -0.100, -0.059, -0.054, 0.001]
depth_calibration = np.array((9.15, 6.30 , 8.65, 8.72, 9.44))  # voltage values for depth-probe signal normalization
    
p1_solid_q = 558.1
p2_solid_q = -7.01
    
p1_scale_volt = 0.7166
p2_scale_volt = 195.0
    
data_processor.calibrate('voltage', p1_depth, p2_depth)
data_processor.calibrate('solid_q', p1_solid_q, p2_solid_q)
data_processor.calibrate('scale_voltage', p1_scale_volt, p2_scale_volt)
data_processor.calibrate('voltage_calibration', depth_calibration)

# start data processing of test no. 01809, with 3 meta data files (for three probe types) that are stored in meta_data_dir
data_processor.launch('01809', 3, meta_data_dir)

```
A full example for processing data is provided with the application [examples][3].

[1]: https://infoscience.epfl.ch/record/231182
[3]: https://github.com/sschwindt/pydroscape/tree/master/examples/e_data_processing_example.py