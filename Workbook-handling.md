# `e_xlsx` reads and manipulates workbooks
Module name: `pydroscape.e_xlsx`

Requirements: `openpyxl`

Recommended usage: `import pydroscape.e_xlsx as psx`
***
Table of Contents<br/>

[Description](#desc)<br/>
[Routines](#rout)<br/>
[Example](#expl)
***
## <a name="desc"></a>Description 
Reads and write data from and to workbooks (xls / xlsx files).

## <a name="rout">Routines
### Open Workbook in read mode
```python
workbook = psx.read_book('/dir/to/workbook.xlsx')
```
|Function   | Explanation   |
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
|Function   | Explanation   |
|-----------|:--------------|
|`write_data2cell(column, row, value)`| Write a cell `value` to `column` (e.g., `column='A'`) and `row` (e.g., `row=1`)|
|`write_data2column(column, start_row, data_list)`| Write column data to `column` (e.g., `column='D'`) starting at a defined row (e.g., `start_row=3`). `data_list` is a LIST object with any kind of variable.|
|`write_data2row(row, start_col, data_list, **col_skip, **end_col)`| Write data to `row` (e.g., `row=12`) starting at a defined column (e.g., `start_col='C'`). `data_list` is a LIST object with any kind of variable. The optional argument `col_skip` provides the option to write data only to every second column (e.g., `col_skip=2`). The default is `col_skip=1`. The optional argument `end_col` enforces to stop writing data at a user-defined column (e.g., `end_col='XZ'`). The default is `end_col='XFA'`. |
|`save_close_wb(full_file_path)`| Saves and closes the workbook to `full_file_path` (e.g., `full_file_path='D:/docs/new_wb.xlsx'`).|


## <a name="expl"></a>Usage (example)

```python
import pydroscape.e_xlsx as psx
a_workbook = psx.read_book('D:/Documents/a_workbook.xlsx')
a_workbook_data_matrix = workbook.read_matrix(start_col='C', start_row=4)  # reads all coherent data from a workbook
row_data = a_workbook.read_row_str(3, 'C')
column_data = a_workbook.read_column('B', 4)
a_workbook.close()
```
A full example is provided with application [example (1)][1] and [example (2)][2].

[1]: https://github.com/sschwindt/pydroscape/tree/master/examples/e_xlsx_example_1.py
[2]: https://github.com/sschwindt/pydroscape/tree/master/examples/e_xlsx_example_2.py