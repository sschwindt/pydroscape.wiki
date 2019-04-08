[Python Anaconda (3.x)][1] and [Spyder IDE][2] are recommended for using `pydroscape`. For more information on the usage of QGIS with Python, go to [the bottom section of this page](#pyqgis).

1. Clone pydroscape (or download as zip / tar.bz file).

 * Open Git Bash (Windows) or Terminal (Linux or Mac)
 * `cd` to the target directory (e.g., on Windows, `D:/python_utils/`):
    ```
    cd 'D:/python_utils/'
    git clone https://github.com/sschwindt/pydroscape
    cd pydroscape/
    ```

1. Locate and load Python

 * If not yet installed: Install [Python3](https://www.python.org/downloads/), [Git](https://git-scm.com/download/win) and a text editor of your choice.
 * Windows: Add Python the [System Paths](https://www.pythoncentral.io/add-python-to-path-python-is-not-recognized-as-an-internal-or-external-command/)
 * Open Python3 (either in via Terminal or start manually)


1. Navigate to the `pydroscape` installation folder and `import` the package

 * Terminal:
    ```
    cd 'D:/Python_Utils/'
    python
    >>> import pydroscape as pye
    ```

 * In Python:
    ```
    import os
    sys.path.append('D:/Python_Utils/')
    >>> import pydroscape as pye
    ```

1. Use `pydroscape` functions (`pye.e_...` see following pages)

***
### <a name="pyqgis"></a> Additional information on using QGIS
1. For geovisualizations, download the latest stable [QGIS 3.x version][3]

1. Use `qgis` in Python3:
   * Option 1: Define `C:\Program Files\QGIS 3.x\bin\python-qgis.bat` as Python interpreter with any IDE.
   * Option 2: Use Python Anaconda create a new environment with Anaconda Navigator. In that new environment, search for _qgis_ and install the package. _Note that installing _qgis_ in the base (root) environment will fail because of subversioning of packages used/incorporated in _qgis_, which are older than the ones installed in the regularly updated base environment._

For installing additional packages to QGIS' `C:\Program Files\QGIS 3.x\bin\python-qgis.bat`, use the `OSGeo4W` Shell (`OSGeo4W` hosts Python environments for QGIS):

 * Open OSGeo4W installer and type install python3-pip
 * Open the OSGeo4W shell and type: `call C:\OSGeo4W64\bin\python-qgis.bat`
 * In OSGeo4W shell type: `pip3 install PACKAGE   # e.g., pip3 install pandas`

More information on running `qgis.core` in standalone Python scripts and troubleshooting with important `qgis` is provided on the [official QGIS website][4].

***

[1]: https://www.anaconda.com/distribution/
[2]: https://www.spyder-ide.org/
[3]: https://www.qgis.org/en/site/forusers/download.html
[4]: https://docs.qgis.org/3.4/en/docs/pyqgis_developer_cookbook/intro.html#python-applications