# `e_geostat` calculates raster statistics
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
|`align_raster(raster2align_path, *args)`| .|
|`correlate_rasters(ras_1, ras_2, output_dir, *args, **kwargs)`| |
|`flatten_array(array)`| .|
|`raster2array(file_name, *args, **kwargs)`| .|
|`set_reference_raster(*ref_ras_name)`| .|
|`stat_pearson_r(X, Y)`| |
|`no_data_value`|d.|
|`reference`|.|
|`reference_proj`||
|`reference_trans`| |
|`band_ref`| |
|`x_ref` / `y_ref`||
|`reference_file`| |
 
## <a name="explu"></a>Usage (example)

```python
from pydroscape.f_utilities import *

```
A full example for calculating raster statistics and the correlation between two rasters is provided with the application [examples][3].

[3]: https://github.com/sschwindt/pydroscape/tree/master/examples/e_xlsx_example_1.py