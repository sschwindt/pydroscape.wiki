# `e_sed1d` calculates cross-section averaged (1D) sediment transport from HEC-RAS calculation results
Module name: `pydroscape.e_sed1d`

Requirements: `numpy`, [HEC-RAS][1]

Recommended usage: `import pydroscape.e_sed1d as pss`

***
Table of Contents<br/>

* [Sediment transport and Code Capacities](#descs1)<br/>
* [Routines](#routs1)<br/>
* [Preparation of Input Data and Code Usage](#expls1)
***

## <a name="descs1"></a>SEDIMENT TRANSPORT AND CODE CAPACITIES
`e_sed1d` calculates cross-section-averaged solid discharge based on [HEC-RAS][1] output of hydraulic data. Currently, the following sediment transport calculation formulae are implemented:

  * Meyer-Peter and Müller (1948) ([see discussion papers][5])
  * [Ackers and White (1973 / 1993)][4]
  * [Recking (2013)][6]
 
Please note that any 1D cross-section-averaged sediment transport calculation is subjected to important uncertainty. Thus, `e_sed1d` provides more a qualitative comparison of the sediment transport capacity of river sections based on the energy slope, flow depth, velocity, and other cross-section specific parameters calculated with [HEC-RAS][1] (please visit the USACE's [website][1] for more information on HEC-RAS).
Sediment transport still represents a question mark in river science, and, to the Author's best knowledge, there is no generally applicable maths that reliable calculate sediment transport. 
The subject is complex enough that even Albert Einstein's son, Hans-Albert Einstein, could only establish one of the most interesting concepts for calculating solid transport in rivers, but even his method is not performing satisfactorily.
Nevertheless, Hans-Albert Einstein wrote one of the best descriptions of sediment transport in 1950 and the lecture of his Technical Bulletin [_The Bed-Load Function for Sediment Transportation in Open Channel Flows_][7] offers decent conceptual descriptions.

`e_sed1d` currently includes the computation of solid discharge according to the following formulae:

| **Formula name**   |    **Year** |  **Type**|
|:-------------------|-------------|:----------|
|  [Ackers \& White][4]  |       1973   |    Bed load and suspended load|
|  [Meyer-Peter \& Mueller][5] |  1948   |    Bed load|
|  [Recking][6]   |               2013    |   Bed load|

All solid transport formulae have some restrictions and requirements. In `e_sed1d` notation, the variable _Q<sub>ini</sub>_ is the threshold discharge (in m<sup>3</sup>/s) for the beginning of sediment transport according to the applied formula (calculation method) and based on the _D<sub>m</sub>_ of each grain mixture.

Ackers \& White
-----------------

**Application issues** 
 * requires _D<sub>35</sub>_
 * _Q<sub>ini</sub>_ supposes rectangular cross-section and the hydraulic radius _R<sub>h</sub>_ correspond approximately to the flow depth _h_ (error prone)
 

Recking
-------

**Application issues**

 *  requires _D<sub>50</sub>_
 *  _D<sub>84</sub>_ should be given but is not compulsory (otherwise: _D<sub>84</sub>_ = 2 x _D<sub>50</sub>_ according to Wolman (1954))
 *  non-modal formula


Meyer-Peter \& Müller
-----------------------

**Application issues**

 * requires _D<sub>m</sub>_ or _D<sub>50</sub>_ and _D<sub>90</sub>_

Other sediment transport formulae 
---------------------------------
Here a list of other sediment transport formulae (and their application limits) that are currently not implemented in `e_sed1d`.

|Formula | Year | Grain size (mm)| Froude number | Channel slope _J<sub>f</sub>_ (%) | Flow depth (m)| Other|
|:-------|------|----------------|---------------|-------------|-------------|-------------|
|Ackers \& White | 1973 | 0.04 < _D<sub>35</sub>_ < 4.0|Fr < 0.8   | -	 | (< 0.4  ?)  | -    |
|Bagnold |1980| -                 |Fr < 0.8    | -			             | -                       | -             |
|Barry |2005  | -                   |Fr < 0.8    | -			             | -                       | -             |
|Einstein |1950| 0.8 < _D<sub>35</sub>_ < 28.6| -       | -		               | -                       | -             |
|Engelund \& Hansen|1967| 0.154 < _D<sub>m</sub>_ < 5.0|0.1 < Fr < 10| -		         | -                       | -              |
|                       |                     | 0.04 < _D<sub>35</sub>_ < 4.0|         |   	               |                         |               |
|Meyer-Peter \& Mueller |1948 | 0.4 < _D<sub>i</sub>_ < 30.0     |0.0001< Fr < 639| 0.04<_J<sub>f</sub>_<2.0 |0.01 < h < 1.2         |0.002 < q < 2 [m<sup>2</sup>/s]   |
|                  |                |                          |               |   	               |                         | 0.25 < s < 3.2  [-]|	
|Parker |1990|0.54 < _D<sub>i</sub> < 28.6|Fr < 0.8    | -			             | -                       | -            |
|Recking |2013|	-|			|			-			    | -			             | -                       | -            |
|Rickenmann | 1991 | 0.4 < _D<sub>m</sub>_| -          | 0.1<_J<sub>f</sub>_<20.0     | -                       | -    |
|                  |                |  _D<sub>90</sub>_/_D<sub>30</sub>_ < 8.8      |            |   	               |                         |    |	
|Smart \& Jaeggi|1983| 0.4 < _D<sub>m</sub>_        | -             | 0.2<_J<sub>f</sub>_<20.0     | -                       | -    |
|                  |                |  _D<sub>90</sub>_/_D<sub>30</sub>_ < 8.8   |               |   	               |                         |    |	
|Van Rijn|1984|0.6 < _D<sub>i</sub>_ < 2.0     | -             | -			             |  0.5 < h               | 0.2 < u [m/s]|
|Wilcock | 2008 | -|-|-|-|-|

# <a name="routs1"></a>ROUTINES
`e_sed1d` contains the `Launcher` class with the following routines (`pss.SedimentTransport1D.FUNCTION`):

|FUNCTION| Description   |
|:-----------|:--------------|
|`calculate(method)`| Start sediment calculation with e_sed1d.SedimentTransport1D.calculate(method).|
|`set_input_file_directory(new_dir)`| Set the input file directory where a file named `HECRAS.csv` and another file named `GrainData.csv` are stored. For example (Windows): `new_dir='D:/sediment/input_files/'` (recommended: use `'/'` at the end of the directory).|
|`set_output_file_directory(new_dir)`| Set the output file directory where _MethodName.xlsx_ will be produced. For example (Windows): `new_dir='D:/sediment/output/'` (recommended: use `'/'` at the end of the directory).|


`pss.SedimentTransport1D` uses global variables that control where `e_sed1d` reads and outputs files

|VARIABLE| Explanation|
|:-----------|:--------------|
|`input_file_dir`| The input file directory where a file named `HECRAS.csv` and another file named `GrainData.csv` are stored. For example (Windows): `input_file_dir='D:/sediment/input_files/'` (recommended: use `'/'` at the end of the directory).|
|`output_file_dir`| The output file directory where _MethodName.xlsx_ will be produced. For example (Windows): `output_file_dir='D:/sediment/output/'` (recommended: use `'/'` at the end of the directory).|

 
# <a name="expls1"></a>USAGE AND INPUT DATA PREPARATION

Input file preparation
======================

The evaluation of the solid discharge based on this program requires at least three different discharges and three classification values of the grain size distribution (e.g. _D<sub>30</sub>_, _D<sub>50</sub>_ and _D<sub>90</sub>_). All input files need to be placed in the same folder as the program.

Preparation of data from HEC-RAS
--------------------------------

`e_sed1d` uses hydraulic parameters produced with HEC-RAS. For the usage of HEC-RAS, please refer to the [USACE's website][1]. The [ETH Zürich's Basement][9] represents a powerful alternative for producing similar hydraulic data.
The file ***HECRAS*.*csv*** needs to be prepared based on HEC-RAS data output and ***HECRAS*.*csv*** requires the following structure.

|**Col.No.**|    **Alphabetic**|  **Variable** |     **Unit**  |      **Description**|
|:------|---| :------|:------|:------|
|Col. 01|  A| River Reach    |   \[string\]    |  River name|
|Col. 02|  B| River Sta| \[m\]|   Position on the longitudinal river axis|
|Col. 03|  C| Profile|   \[string\]|      Name of computation profile (e.g., HQ 2.33)|
|Col. 04|  D| Q Total|   \[m<sup>3</sup>/s\] |  River discharge|
|Col. 05|  E| Min Ch El| \[m a.s.l.\] |   Minimum level of channel Cross section|
|Col. 06|  F| Hydr Radius L  |   \[m\]|   Hydraulic radius left bank|
|Col. 07|  G| Hydr Radius C  |   \[m\]|   Hydraulic radius channel center|
|Col. 08|  H| Hydr Radius R  |   \[m\]|   Hydraulic radius right bank|
|Col. 09|  I| Top W Act Left |   \[m\]|   Top width of active left bank|
|Col. 10|  J| Top W Act Chan |   \[m\]|   Top width of active channel|
|Col. 11|  K| Top W Act Right |  \[m\]|   Top width of active right bank|
|Col. 12|  L| Vel Left|  \[m\]|   Flow velocity left bank|
|Col. 13|  M| Vel Chnl|  \[m\]|   Flow velocity main channel|
|Col. 14|  N| Vel Right| \[m\]|   Flow velocity right bank|
|Col. 15|  O| Froude \# Chl |  \[-\]|   Froude number of the channel (if 1: HEC-RAS computation error likely)|
|Col. 16|  P| Frctn Slope |      \[m/m\]| Friction (energy) slope between two sections|

The code examples include an example [HECRAS.csv][2] file for an HEC-RAS assessment of a small Vanilla river.

Grain data
----------

The file ***GrainData*.*csv*** may contain information about several sediment types that can be found along the river. The required unit of the grain diameters entered is \[m\]. When not all information is available, leave the according fields free, if it is not compulsory for the applied sediment transport method (see next section). It is possible to define as many grain size distributions as wanted. `e_sed1d` computes the mean diameter _D<sub>m</sub>_ automatically based on the input, if the value is not user-defined. The same applies for the maximum diameter _D<sub>max</sub>_, which then is approximated based on the closest value entered (e.g., _D<sub>max</sub>_ = _D<sub>closest</sub>_ / (100 - _\%_{closest}_). Every distribution must have a name. The file requires the following structure:

|**Mixture:**|**Name 1**|   |**Name 2**|   |**\...** |  
|:-----------|----------|---|----------|---|---------|
| _D<sub>10</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>16</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>20</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>30</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>35</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>40</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>50</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>60</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>70</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>80</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>84</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>90</sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>max</sub>_ |    _value_ | \[m\] | _value_ | \[m\] |  \...     | 
| _D<sub>m </sub>_ |     _value_ | \[m\] | _value_ | \[m\] |  \...     | 


The code examples include an example [GrainData.csv][8] file from a Vanilla river.

Output
======

The program creates an *Excel* file named _MethodName.xlsx_ which is created in the same folder where the program is. If the same method is applied twice, the program will overwrite the existing file _MethodName.xlsx_.
**Computation results: _MethodName.xlsx_**

  *  **Summary** - List of input data
  *  **Incipient motion** - Discharges for incipient grain motion, based on  _D<sub>m</sub>_ of applied grain mixtures
  *  **Discharge analysis** - Solid discharge for input data (profiles, grain mixtures and discharges)

_Note that `e_sed1d` exceptionally uses [`xlsxwriter`][10] as a pre-compiled alternative (no installation required) for writing the output workbooks. Future versions will switch to using [`e_xlsx`][11]._

Usage
======

The application samples contain a [sample launch file][3] that requests user input on the command line and guides through the application of `e_sed1d`. Users still need to define a [grain size distribution][8] and a [summary file of HEC-RAS][2] output data.
For the usage of HEC-RAS, please refer to their [website][1] or consider [ETH Zürich's Basement][9] as an alternative for producing the required hydraulic input parameters.


```python

import pydroscape.e_sed1d as pss

method = 'mpm'  # other options for method: 'AW', 'AWmod', 'Rec13' (upper and lower case do not matter)

sediment_container = pss.SedimentTransport1D(False)  # the BOOL=False argument initiates e_sed1D with messages (silence=False)
sediment_container.set_input_file_directory(os.path.dirname(__file__) + '/sample_data/text/sediment_calculation_1D/')
sediment_container.set_output_file_directory(os.path.dirname(__file__) + '/output/')
sediment_container.calculate(method)


```

The full example for processing data is provided with the application [examples][3].

[1]: https://www.hec.usace.army.mil/software/hec-ras/
[2]: https://github.com/sschwindt/pydroscape/tree/master/examples/sample_data/text/sediment_calculation_1D/HECRAS.csv
[3]: https://github.com/sschwindt/pydroscape/tree/master/examples/e_sed1d_example_launch.py
[4]: https://www.icevirtuallibrary.com/doi/10.1680/iwtme.1993.25490
[5]: https://ascelibrary.org/doi/10.1061/%28ASCE%290733-9429%282008%29134%3A12%281780.2%29
[6]: https://ascelibrary.org/doi/10.1061/%28ASCE%29HY.1943-7900.0000653
[7]: https://naldc.nal.usda.gov/download/CAT86201017/PDF
[8]: https://github.com/sschwindt/pydroscape/tree/master/examples/sample_data/text/sediment_calculation_1D/GrainData.csv
[9]: http://www.basement.ethz.ch/
[10]: https://xlsxwriter.readthedocs.io/
[11]: https://github.com/sschwindt/pydroscape/wiki/Workbook-handling
