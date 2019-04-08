# `e_plot` creates plots and figures
Module name: `pydroscape.e_plot`

Requirements: `matplotlib`, `numpy`, `mplot3D`

Recommended usage: `import pydroscape.e_plot as psp`
***
Table of Contents<br/>

[Description](#descp)<br/>
[Routines](#routp)<br/>
[Example](#explp)
***
## <a name="descp"></a>Description 
Plots all kind of data either on a simple x-y grid, heatmaps (2D surface maps), or in 3D using `matplotlib`. `e_plot` facilitates plotting with `matplotlib` with simple parameter definitions. A less native but more powerful alternative for high-quality publication figures is [`veusz`][5].

## <a name="routp"></a>Routines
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

 
## <a name="explp"></a>Usage (example)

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
A full example for plotting a heatmap is provided with the application [examples][4].

[1]: https://matplotlib.org/gallery/images_contours_and_fields/image_annotated_heatmap.html
[2]: http://matplotlib.org/users/colormaps.html
[3]: https://matplotlib.org/api/_as_gen/matplotlib.pyplot.legend.html#matplotlib.pyplot.legend
[4]: https://github.com/sschwindt/pydroscape/tree/master/examples/e_plot_xlsx_heatmap.py
[5]: https://veusz.github.io/