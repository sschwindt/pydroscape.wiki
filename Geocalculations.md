# `e_geocalc` calculates raster expressions
Module name: `pydroscape.e_geocalc`

Requirements: `gdal`, `qgis.core`, `qgis.analysis`, `e_geostat`

Recommended usage: `import pydroscape.e_geocalc as psgc`
***
Table of Contents<br/>

[Description](#descgc)<br/>
[Routines](#routgc)<br/>
[Example](#explgc)
***
## <a name="descgc"></a>Description 
`e_geocalc` uses [QGIS][1] to perform raster calculations that became popular with expensive licensed software (whose name will not be mentioned here). Using QGIS in Python is a powerful combination that has always worked flawlessly under Linux. In Windows, however, this combination has caused some headaches, which has driven many users to use legacy licensed products.
Recently (relatively) the problems in Windows with QGIS 3.x (and younger) are fixed and `qgis.core` can be easily imported and used. Please refer to the [installation][2] section for more details.

_Note: `e_geocalc` inherits from `e_geostat`, and therefore, `e_geocalc` represents an extended, more powerful version of `e_geostat`. `pydroscape` uses this dependency for users who only want to work with` gdal` to avoid having to install QGIS._


## <a name="routgc"></a>Routines
The `QgsHandle` class starts a `QgisApplication` for enabling it functionalities. Currently, `e_geocalc` only calculates rasters with the following function (`QgsHandle.FUNCTION(...)`):

|FUNCTION   | Description   |
|-----------|:--------------|
|`calculate_raster(exp, output_ras, input_ras_dirs)`| Calculates the raster calculator expression `exp` with a LIST of `input_ras_dirs` (e.g., `['/home/rasters/raster_1.tif', '/home/rasters/raster_2.tif']`) and saves it to `output_ras` (STR, e.g., `'home/rasters/result.tif'`).|


 
## <a name="explgc"></a>Usage (example)
The syntax for using QGIS' raster calculator differs from the licensed product ones mainly regarding the input raster parameters. Walk through the following steps to launch a raster calculation with QGIS:

1. Set input raster directories, for example:
    ```python
    input_raster1_dir = '/home/rasters/raster_1.tif'  # (or in Windows: 'D:/GeoData/Rasters/raster_1.tif')
    input_raster2_dir = '/home/rasters/another_raster.tif'  # (or in Windows: 'D:/GeoData/Rasters/another_raster.tif')
    ...
    ```

1. Define references to raster bands by adding `@1` to the raster name (without file ending) for usage in the calculator `expression`, for example:
    ```python
    ref_raster1 = 'raster_1@1' # (or more general: input_raster1_dir.split('/')[-1] + '@1')
    ref_raster2 = 'another_raster@1' # (or more general: input_raster2_dir.split('/')[-1] + '@1')
    ...
    ```

1.  Formulate a raster calculator `expression` that uses the references to the input rasters, for example, `expression = '("' + ref_raster1 "' > 0) * ("' ref_raster1 '" + "' ref_raster2 '")'`. Note:
   * The final raster expression will be: `expression = '("raster_1@1" > 0) * ("raster_1@1" + "another_raster@1")'`.
   * The usage of different apostrophes: `""` embrace the reference to the input rasters and `''` embrace code strings.
   * The expression sequence `'("raster_1@1" > 0)` corresponds to an `if` statement (here: `if raster_1 > 0:`). The second sequence (` * ("raster_1@1" + "another_raster@1")'`) corresponds to the `TRUE` case of the `if` statement. A `FALSE` (`else:`) statement can be appended by adding for example '("' + ref_raster1 "' < 0) * ("' ref_raster2 '")'` (i.e., only use `ref_raster2` if `ref_raster1` is smaller than 0).
   * More raster calculator operators can be found in the [QGIS documentation][3] that unfortunately contains very little information. 
   * The following table provides an overview of functions in a popular licensed-product package and how these can be translated into QGIS:

|`arcpy` function| Use in QGIS             | Description               | Example (QGIS)               |
|:---------------|:------------------------|---------------------------|------------------------------|
|`Con`            | `def Con (condition, true_value, false_value): return(condition * trueValue + (not_condition)*false_value)`    | The `Con` can be re-defined in QGIS by a new function that returns `true` when condition is true and `false otherwise. | `ras_out = ("ras1@1" > 12.3) * ("ras1@1"*0.4) + not("ras1@1">12.3) * ("ras1@1" /2)`|
| `isNull`         | `Is Null`                                                    | Similar to `==` operator. May have to predefine Null as None or -9999                                             | `test_value is Null`            |
| `Abs`            | `abs()` or `sqrt(value*value) `                                 | Some versions of QGIS may not support abs() in that case sqrt can be used                                      | `abs(in_ras@1)`                    |
| `Exp`            | `exp()`                                                       | Import math; exp() gives the exponential of the input                                                            | `exp(in_ras@1)`                |
| `Exp10 / Exp2`   | `10^(input)`                                                | Conventional math symbol is used in expression though python uses “10 **in”                                        | `10^(in_ras@1)`       |
| `Int() /Float()` | `int() /float()`                                             | Import math                                                                                                          | `Int(in_ras@1)`                 |
| `log`            | `log10()`                                                    |                                                                                                                      | `log10(in_ras@1)`            |
| `power`         | `("in_ras@1"^ 2)`                                               | Raster is raised to the power n.                                                                                     | `(in_ras@1)^1/10`             |
| `Round down`     | `floor()`                                                     | Rounding to the integer lesser than input                                                                            | `floor(in_ras@1/20000)`       |
| `Round up`       | `ceil()`                                                      | Rounding to the integer greater than input                                                                           | `ceil(in_ras@1/20000)`         |
| `SquareRoot`     | `squareroot()` / `sqrt()`                                            |                                                                                                                      | `squareroot(in_ras@1)`         |                                                                                                               
   
4. Create an `e_geocalc.QgsHandle()` instance (e.g., `geo_container = psgc.QgsHandle()`)

1. Set an output raster directory (e.g., `output_ras = 'home/rasters/result.tif'`)

1. Run the geo calculator, for example:
```python
geo_container.calculate_raster(expression, output_ras, [raster_1, raster_2])
```
   _Note that `expression` contains the references to the input raster band 1 (`'ras...@1'`) and the last argument is a list of full input raster directories (e.g., `['/home/rasters/raster_1.tif', '/home/rasters/raster_2.tif']`)._

***
 
Summary of the above expressions:

```python
import pydroscape.e_geocalc as psgc

# define absolute paths to input rasters
input_raster1_dir = '/home/rasters/raster_1.tif'  # (or in Windows: 'D:/GeoData/Rasters/raster_1.tif')
input_raster2_dir = '/home/rasters/another_raster.tif'  # (or in Windows: 'D:/GeoData/Rasters/another_raster.tif')

# make references to input rasters
ref_raster1 = 'raster_1@1' # (or more general: input_raster1_dir.split('/')[-1] + '@1')
ref_raster2 = 'another_raster@1' # (or more general: input_raster2_dir.split('/')[-1] + '@1')

# write down raster calculator expression
expression = '("' + ref_raster1 "' > 0) * ("' ref_raster1 '" + "' ref_raster2 '")'

# instantiate QgsHandle() object
geo_container = psgc.QgsHandle()

# set output raster directory
output_ras = 'home/rasters/result.tif'

# run raster calculator
geo_container.calculate_raster(expression, output_ras, [raster_1, raster_2])

```


A full example with functional file paths is provided with the [code examples][4].
***

[1]: https://www.qgis.org/en/site/
[2]: https://github.com/sschwindt/pydroscape/wiki/Installation
[3]: https://docs.qgis.org/3.4/en/docs/user_manual/working_with_raster/raster_analysis.html
[4]: https://github.com/sschwindt/pydroscape/tree/master/examples/e_geocalc_example.py
