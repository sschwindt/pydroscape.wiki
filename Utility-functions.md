# `f_utilities` contains some useful functions
Module name: `pydroscape.f_utilities`

Requirements: none

Recommended usage: `from pydroscape.f_utilities import *`
***
Table of Contents<br/>

[Description](#descu)<br/>
[Routines](#routu)<br/>
[Example](#explu)
***
## <a name="descu"></a>Description 
Caculates the minimum, maximum, mean, and standard deviation of rasters and the correlation coefficient ([Pearson's r][1]) between two rasters.

## <a name="routu"></a>Routines
`f_utilities` contains the followinf functions:

|FUNCTION    | Description   |
|:-----------|:--------------|
|`chk_dir(directory)`|Checks if `directory` (STR) exists and creates it if it does not yet exist.|
|`clean_dir(directory)`| Deletes everything (literally everything!) within `directory` (STR). Use carefully: In Windows, `clean_dir('C:/')` will whipe out the _C_ drive.|
|dict_values2list(dictionary)`| The values of a dictionary can be extracted by using `vals = some_dict.values()`. However, the '.values()' function makes 'vals' a function itself. In some cases, it is necessary that `vals` represents a real `list`, which is returned from this function (`list_vars = dict_values2list(dictionary)`).|
|`get_subdir_names(directory)`| Returns a LIST of folder names stored in `directory` (STR).|
|`interpolate_linear(x1, x2, y1, y2, xi)`| Returns a FLOAT value `yi` that is linearly interpolated at `xi` (FLOAT) based on the FLOAT inputs `x1, x2, y1, y2`.|
|`is_number(e)`| Returns TRUE if `e` is a number and FALSE otherwise. |
|`read_file(full_path, col_separator)`|Reads data from any text file (e.g., .csv, .txt, .lvm, ...) that is specified by a full path `full_path` (e.g, `D:/documents/data_file.txt`) and where columns are separated with `col_separator` (e.g., `,`, `;`, or `TAB`).|
|`rm_dir(directory)`| Deletes `directory` (STR) and everything (literally everything!) that is stored there. Use carefully: In Windows, `clean_dir('C:/Windows/')` will whipe out Windows.|
|`str2frac(arg)`| Converts strings to fractional numbers. For example, `fraction = str2frac(arg='3/4')` returns a fraction that is `fraction = 0.75`.|
|`str2num(arg, sep)`| Converts any string to a numbers, when these are separated by `sep`. For example, `number = str2num(arg='7,4', sep=',')` returns `number = 0.74` (float).|
|`str2tuple(arg)`| Converts a comma-separated pair of numbers in a string `arg` to a TUPLE. For example, `tup = str2tuple(arg='67,4')` returns `tup = (67,4)` (TUPLE).|
|`tuple2num(arg)`| Merges a two-element tuple into one FLOAT number. For example, `number = tuple2num(arg=(2,4))` returns `number = 2.4` (FLOAT).|
|`write_data(folder_dir, file_name, data)`| Write a nested list of `data` in the directory `folder_dir` to the file `file_name`. Example (Windows): `write_data('E:/data', 'the_data.txt', data=[['a', 'b', 'c'], [2, 3, 4]])`|
 
## <a name="explu"></a>Usage (example)

```python
from pydroscape.f_utilities import *
a_dictionary = {5: 0.0, 10: 0.0, 15: 0.0, 20: 0.0, 30: 0.0, 40: 0.0, 50: 0.0}
a_list_of_dict_vals = dict_values2list(a_dictionary)
>>> a_list_of_dict_vals = [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
```

A full example for calculating raster statistics and the correlation between two rasters is provided with the application [examples][3].

[3]: https://github.com/sschwindt/pydroscape/tree/master/examples/e_xlsx_example_1.py