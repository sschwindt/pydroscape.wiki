# Preamble
Pydroscape uses logfiles to prompt calculation progress, which are typically stored in the execution directory of the main Python script with the name 'logfile.log'.

All functionalities can be accessed from pydroscape:
```python
import pydroscape as pye
a_workbook = pye.e_...
```

# Plotting
Module name: `pydroscape.e_plot`

## Description 
Plots all kind of data either on a simple x-y grid, heatmaps (2D surface maps), or in 3D using `matplotlib`. `e_plot` facilitates plotting with `matplotlib` with simple parameter definitions

## Requirements
`matplotlib`, `numpy`, `mplot3D`

## Routines
The `Plotter` class contains the following plotting routines:

|Function   | Description   |
|-----------|:--------------|
|`make_heatmap(Z, x_labels, y_labels)`| Create a heatmap of a nested list `Z` that has the size `(y_size, x_size)` (i.e., `Z = [y_size*[x_size elements]]`) with `x_labels` and `y_labels`. [Click here to see an example from matplotlib.][1]|
|`make_surface_plot(x_data, y_data, Z, **plot_type)`| Create a 2D or 3D surface of a nested list `Z` that has the size `(y_size, x_size)` (i.e., `Z = [y_size*[x_size elements]]`) with `x_data` (LIST) and `y_data` (LIST). `plot_type` is an optional argument that defines the plot type (default `plot_type='surface'`). For 3D plotting, set `plot_type` either to `'surface'`, `'trisurf'`, or `'scatter3D'`. For 2D plotting, set `plot_type` either to `'contour'`, `'contourf'`, `'pcolormesh'`, or `'streamplot'`.|
|`make_x_y_plot(x_data, y_data, Z, **plot_type)`| Create an x-y plot `x_data` and `y_data`. `plot_type` is an optional argument that defines the plot type (default `plot_type='plot'`). Other options for setting `plot_type` are `'bar'`, `'barh'` (horizontal bar plot), `'hist'`, or `'scatter'`.|

Depending on variable settings, every `make_...PLOT` function will show and save the final result (figure). The following table lists control variables and their default settings.

|SETTING| Variables|
|:-----------|:--------------|
|FONTS |`font_family = 'sans-serif'`<br/>`font_name = 'Arial'`<br/> `font_size = 10.0`<br/> `font_style = 'normal'`<br/> `font_weight = 'medium'`<br/> `number_format = '%02f'`|
|GRID|`grid_line_color = 'gray'`<br/> `grid_line_style = '-'`<br/> `grid_line_width = 0.5`|
|AXES| `x_label = 'undefined x-label'`<br/>`x_lim = (0, 1)`<br/>`x_lim_mode = False`<br/>`x_tick_mode = False`<br/>`x_ticks = []`<br/>`x_err_type = []`<br/><br/>`y_label = 'undefined y-label'`<br/>`y_lim = (0, 1)`<br/>`y_lim_mode = False`<br/>`y_ticks = []`<br/>`y_tick_mode = False`<br/>`y_err_type = []`<br/><br/>`z_label = 'undefined z-label'`<br/>`z_lim = (0, 1)`<br/>`z_lim_mode = False`<br/>`z_ticks = []`<br/>`z_tick_mode = False`|
|LABELS|`data_labels = ['']  ` list of strings<br/>`data_line_style = ['-']`<br/>`data_line_width = 0.5`<br/>`plot_title = 'Title'`<br/>`plot_title_mode = False`|
|COLORS|`alpha_value = 1.0  ` FLOAT between 0 and 1<br/>`face_color = 'w'`<br/>`edge_color = 'k'`<br/> `color_map_type = 'Greys'` [see more colormaps][2]  <br/>`bar_color = 'green'`|
|COLORBARS|`colorbar_aspect = 10`<br/>`colorbar_draw_edges = False`<br/>`colorbar_format = '%.2f'`<br/>`colorbar_label = ''`<br/>`colorbar_shrink = 1.0`<br/>`colorbar_ticks = None` LIST of ticks<br/>`colorbar_min_val = 0`<br/>`colorbar_max_val = 1`|
|LEGEND|`legend_active = False`<br/>`legend_edge_color = 'gray'`<br/>`legend_face_color = 'w'`<br/>`legend_frame_alpha = 1`<br/>`legend_loc = 'upper_right'`<br/>[More options for legend settings][3] (not implemented)|
|FIGURE LAYOUT|`width = 6.0 ` FLOAT defining inches<br/>`height = 4.0` FLOAT defining inches<br/>`resolution = 300` INT defining dpi<br/>`fig_boxes = 'tight'` or INT in inches<br/>`save_fig = True`<br/>`save_fig_dir = os.path.abspath(os.path.dirname(__file__)) + '/figure.png'`<br/>`show_fig = False` <br/> `subplot_cols = 1`<br/>`subplot_rows = 1`<br/>`subplot_index = 1`<br/>`subplot_share_x = False`<br/>`subplot_share_y = False`|
|PLOT TYPE SPECIFIC|`contour_interval_no = 10`<br/><br/>`heatmap_annotation = ''` STR of format: `'{x:.1f} t'`<br/><br/>`hist_class_numbers = 10` INT required for histogram plots<br/><br/>`stream_arrow_size = 2 `<br/> `stream_arrow_style = '-\|>' ` other options: `->, -, -[, <-, <->, <\|-\|>, ]-, ]-[, \|-\|` |

 
## Usage (example)

```python
import pydroscape.e_plot as psp

x_data_labels = ['Apples', 'Oranges', 'Bananas', 'Pineapples', 'Jackfruit']
y_data_labels = ['South America', 'Central America', 'North America']

a_plot = psp.Plotter()
a_plot.width = 6.0  # figure width in inches
a_plot.height = 9.0  # figure height in inches
a_plot.font_size = 11.0  # set font_size
a_plot.legend_active = True  # put a legend
a_plot.y_label = 'A data y label'
a_plot.color_map_type = 'RdYlGn'  # put trendy colors
a_plot.colorbar_min_val = 0  # set a minimum value for colors
a_plot.colobar_label = 'Fruit production rate per year and country'  # Define a colorbar label
a_plot.colorbar_aspect = 20  # modify a colorbar shape
a_plot.save_fig_dir = 'D:/this_is_where_I_store/fruits.png'  # name of the heatmap
a_plot.make_heatmap(a_workbook_data_matrix, x_data_labels, y_data_labels)  # creates and saves the heatmap

```


# Workbook handling
Module name: `pydroscape.e_xlsx`
Recommended usage: `import pydroscape.e_xlsx as psx`

## Description
Reads and write data from and to workbooks (xls / xlsx files).

## Requirements
`openpyxl`

## Routines
### Open Workbook in read mode
```python
workbook = psx.read_book('/dir/to/workbook.xlsx')
```
|Function   | Description   |
|-----------|:--------------|
|`read_cell(column, row)`| Reads a cell value from column (e.g., `column='A'`) and row (e.g., `row=1`)|
|`read_column(column, start_row)`| Reads column data from `column` (e.g., `column='D'`) starting at a defined row (e.g., `start_row=3`) until it hits an empty cell.|
|`read_row(row, start_col)`| Reads row data from `row` (e.g., `row=12`) starting at a defined column (e.g., `start_col='C'`) until it hits an empty cell. The maximum row is `XFA`.|
|`read_matrix(start_col, start_row)`| Reads matrix data starting from `start_col` (e.g., `start_col=B`) and `start_row` (e.g., `start_row=2`) until it hits an empty cell.|
|`close_wb()`| Closes the workbook.|

`e_xlsx` will always first try to convert every cell value into a `float` number. If that is not possible, the string value of non-empty cells is returned.

After reading data from a workbook, use `close_wb()` to avoid that Python locks the workbook.

### Open Workbook in write mode
```python
workbook = psx.full_handle('/dir/to/workbook.xlsx')
```
|Function   | Description   |
|-----------|:--------------|
|`write_data2cell(column, row, value)`| Write a cell `value` to `column` (e.g., `column='A'`) and `row` (e.g., `row=1`)|
|`write_data2column(column, start_row, data_list)`| Write column data to `column` (e.g., `column='D'`) starting at a defined row (e.g., `start_row=3`). `data_list` is a LIST object with any kind of variable.|
|`write_data2row(row, start_col, data_list, **col_skip, **end_col)`| Write data to `row` (e.g., `row=12`) starting at a defined column (e.g., `start_col='C'`). `data_list` is a LIST object with any kind of variable. The optional argument `col_skip` provides the option to write data only to every second column (e.g., `col_skip=2`). The default is `col_skip=1`. The optional argument `end_col` enforces to stop writing data at a user-defined column (e.g., `end_col='XZ'`). The default is `end_col='XFA'`. |
|`save_close_wb(full_file_path)`| Saves and closes the workbook to `full_file_path` (e.g., `full_file_path='D:/docs/new_wb.xlsx'`).|


## Usage (example)

```python
import pydroscape.e_xlsx as psx
a_workbook = psx.read_book('D:/Documents/a_workbook.xlsx')
a_workbook_data_matrix = workbook.read_matrix(start_col='C', start_row=4)  # reads all coherent data from a workbook
row_data = a_workbook.read_row_str(3, 'C')
column_data = a_workbook.read_column('B', 4)
a_workbook.close()


```
[1]: https://matplotlib.org/gallery/images_contours_and_fields/image_annotated_heatmap.html
[2]: http://matplotlib.org/users/colormaps.html
[3]: https://matplotlib.org/api/_as_gen/matplotlib.pyplot.legend.html#matplotlib.pyplot.legend