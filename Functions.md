# Preamble
Pydroscape uses logfiles to prompt calculation progress, which are typically stored in the execution directory of the main Python script with the name 'logfile.log'.

All functionalities can be accessed from pydroscape:
```python
import pydroscape as pye
a_workbook = pye.e_...
```

# `e_plot`

## Description 
Plots all kind of data either on a simple x-y grid, heatmaps (2D surface maps), or in 3D using `matplotlib`. `e_plot` facilitates plotting with `matplotlib` with simple parameter definitions

## Requirements
`matplotlib`, `numpy`, `mplot3D`

## Routines

## Example

```python
import pydroscape as pye

x_data_labels = range(0, 10)
y_data_labels = range(0, 10)

a_plot = pye.e_plot.Plotter()
a_plot.width = 6.0  # figure width in inches
a_plot.height = 9.0  # figure height in inches
a_plot.font_size = 11.0  # set font_size
a_plot.legend_active = True  # put a legend
a_plot.y_label = 'A data y label'
a_plot.color_map_type = 'RdYlGn'  # put trendy colors
a_plot.colorbar_min_val = -1  # set a minimum value for colors
a_plot.colobar_label = 'Pearson r [--]'  # Define a colorbar label
a_plot.colorbar_aspect = 20  # modify a colorbar shape
a_plot.save_fig_dir = 'D:/this_is_where_I_store/beers.png'  # name of the heatmap
a_plot.make_heatmap(a_workbook_data_matrix, x_data_labels, y_data_labels)  # creates and saves the heatmap

```


# `e_xlsx`

## Description
Reads and write data from and to workbooks (xls / xlsx files).

## Requirements
`openpyxl`

## Routines

## Example

```python
import pydroscape as pye
a_workbook = pye.e_xlsx.read_book('D:/Documents/a_workbook.xlsx')
a_workbook_data_matrix = workbook.read_matrix(start_col='C', start_row=4)  # reads all coherent data from a workbook
row_data = a_workbook.read_row_str(3, 'C')
column_data = a_workbook.read_column('B', 4)
a_workbook.close()


```
