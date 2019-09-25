# `e_geostat` calculates raster statistics
Module name: `pydroscape.e_geostat`

Requirements: `osgeo`, `numpy`

Recommended usage: `import pydroscape.e_geostat as psg`
***
Table of Contents<br/>

[Description](#descg)<br/>
[Routines](#routg)<br/>
[Example](#explg)
[Direct functions](#directs)
***
## <a name="descg"></a>Description 
Caculates the minimum, maximum, mean, and standard deviation of rasters and the correlation coefficient ([Pearson's r][1]) between two rasters. All `e_geostat` functions are also available in [`e_geocalc`][4], which inherits `e_gestat.GeoHandle`.

## <a name="routg"></a>Routines
`e_geostat` contains the `GeoHandle` class with the following routines:

|FUNCTION    | Description   |
|:-----------|:--------------|
|`align_raster(raster2align_path, *args)`| Aligns an input raster (`raster2align_path`) with a reference raster (`psg.GeoHandle.reference_file`). The process includes alignment of the input raster to the _x_ and _y_ coordinates, _Band_ type, _GeoTransformation_, and _Projection_ of the reference raster. The raster is saved in the raster input directory with the extension _a.tif_. The optional argument can be a string with the full path to the reference raster (should be in _tif_ format).|
|`correlate_rasters(ras_1, ras_2, output_dir, *args, **kwargs)`| Calculates [Pearson's r][1] between `ras_1` and `ras_2`. `output_dir` is the direction where the function writes raster statistics in a textfile named _correlation\_spec.txt_. Optional keyword arguments (`kwargs`) are `normalize` and `spec`. `normalize` is a boolean variable that squeezes all raster data into values between 0.0 and 1.0 using a [sigmoid function][2] (default: `normalize=True`). `spec` is a string used in the name of the output textfile (default: `spec='c'`).|
|`flatten_array(array)`| Converts an array into a list by concatenating the rows (sublist) of a list. The typical usage is: `list_of_array = list(psg.GeoHandle.flatten_array(array))`.|
|`raster2array(file_name, *args, **kwargs)`| Converts a raster provided with `file_name` into an array. The optional keyword arguments (`kwargs`) `normalize` is a boolean variable that squeezes all raster data into values between 0.0 and 1.0 using a [sigmoid function][2] (default: `normalize=True`).|
|`set_reference_raster(*ref_ras_name)`| Sets a reference raster that is used in `psg.GeoHandle.align_raster(...)`. The optional argument `ref_ras_name` is a string of a full path for the reference raster. If this optional argument is not provided, this function uses `psg.GeoHandle.reference_file` as reference file (default).|
|`stat_pearson_r(X, Y)`| Returns the pearson correlation coefficient ([Pearson's r][1]) of two vectors (lists) `X` and `Y` (same length). `psg.GeoHandle` builds on `X` and `Y` lists of raster arrays created with the `psg.GeoHandle.flatten_array(...)` function.|

`psg.GeoHandle` uses some global variables that may be modified to tailor the functions to the input data (rasters). The following table lists these variables (`psg.GeoHandle.VARIABLE`).

|VARIABLE| Explanation|
|:-----------|:--------------|
|`no_data_value`|Float number that defines data values to be ignored in raster statistics. The default value is `-999.9`, with the consequence that all pixels with a value of -999.9 are set to `np.nan` when the `psg.GeoHandle.raster2array(...)` function is called.|
|`reference`|Should not be changed by user.|
|`reference_proj`| String of the reference projection used in the `psg.GeoHandle.align_raster(...) function`. This variable is automatically assigned from the reference raster. Modify the reference raster (provided with `psg.GeoHandle.reference_file`) to change the projection for raster alignment.|
|`reference_trans`| Tuple of the reference geotransformation used in the `psg.GeoHandle.align_raster(...) function`. This variable is automatically assigned from the reference raster. Modify the reference raster (provided with `psg.GeoHandle.reference_file`) to change the geotransformation for raster alignment.|
|`band_ref`| `gdal.Band` of the reference projection used in the `psg.GeoHandle.align_raster(...)` function. This variable is automatically assigned from the reference raster. Modify the reference raster (provided with `psg.GeoHandle.reference_file`) to change the band for raster alignment.|
|`x_ref` / `y_ref`| Integer of the reference projection colmuns and rows used in the `psg.GeoHandle.align_raster(...) function`. These variables are automatically assigned from the reference raster. Modify the reference raster (provided with `psg.GeoHandle.reference_file`) to change the x-/y-reference for raster alignment.|
|`reference_file`| String of the full directory of the reference raster that is used in the `psg.GeoHandle.align_raster(...)` and `psg.GeoHandle.set_reference_raster(...)` for raster alignment. The default value is `'empty'` and should be changed to, for example, `'D:/rasters/reference_ras.tif'` (use _.tif_ format).|
 
## <a name="explg"></a>Usage (example)
_Note that if [`e_geocalc`][4] is imported in a script, there is no need to import `e_geostat` because `e_geocalc.QgsHandle` inherits `e_geostat.GeoHandle`._

A simple application example of `e_geostat` only:
```python
import pydroscape.e_geostat as psg

geo_container = psg.GeoHandle()
geo_container.reference_file = 'D:/rasters/raster_ref.tif'
raster_1 = 'D:/rasters/raster_1.tif'
raster_2 = 'D:/rasters/raster_2.tif'
geo_container.correlate_rasters(raster_1, raster_2, 'D:/rasters/output/', normalize=True, spec="test")

```

A full example for calculating raster statistics and the correlation between two rasters is provided with the application [examples][3].

## <a name="directs"></a>Direct functions(example)
`pydroscape` comes with built-in geospatial functions for converting vector (polygon, point or line shapefiles) to rasters (GeoTIFF), and vice versa. These functions are available as:

* `pydroscape.raster2vector(src_raster, target_dir, dst_layername, field_name="gridcode")` where:
   - src_raster: STR of full directory of a source raster
   - target_dir: STR of the directory where the shapefile will be created
   - dst_layername: STR of new shapefile name (without .shp ending)
   - field_name: STR of fieldname for raster value storage
* `pydroscape.vector2raster(input_shp, output_dir, output_raster_name, reference_raster, gdalformat='GTiff', burn_value=1)` where
   - input_shp: STR of full directory to a shapefile
   - output_raster: STR of full directory for the new raster
   - reference_raster: STR of full directory to the reference image raster
   - gdalformat: STR - either 'GTiff'
   - burn_value: FLOAT / INT value for the output image pixels

[1]: https://en.wikipedia.org/wiki/Pearson_correlation_coefficient
[2]: https://en.wikipedia.org/wiki/Sigmoid_function
[3]: https://github.com/sschwindt/pydroscape/tree/master/examples/e_geostat_example.py
[4]: https://github.com/sschwindt/pydroscape/wiki/Geocalculations