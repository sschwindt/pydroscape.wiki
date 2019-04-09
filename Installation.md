## Getting started with Python (Beginners)
For beginners: The most basic program required for using `pydroscape` is a Python3 interpreter. There are a large number of python interpreters that are loaded in powerful environments. Recommended environments for `pydroscape` are:

* Either [QGIS / OSGeo4W][3] (recommended for geodata processing, see [bottom section of this page](#pyqgis))
* Or [Python Anaconda (3.x)][1]  (recommended for signal processing and datalogger analyses)

Integrated Development Environments (IDEs) enable working with Python efficiently. Most IDEs performs best on a specific platform (Linux, Windows, or MacOS) and here are just two recommendations for working with `pydroscape`:

 * For geospatial analyses use [PyCharm's Community Edition][6] and define `C:\Program Files\QGIS 3.x\bin\python-qgis.bat` as Project interpreter (Windows) or the standard Python interpreter on Linux (better integrated)
 * For data logger signal processing, analyses, and plotting, use [Spyder IDE][2], which can be installed from [Python Anaconda's Navigator][1]

For more information regarding the usage of QGIS with Python, go to [the bottom section of this page](#pyqgis).


## Download `pydroscape`
1. Clone `pydroscape` (or download as zip / tar.bz file).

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

1. Import and use `pydroscape` functions (`pye.e_...` see following pages)

***
## <a name="pyqgis"></a> Additional information on using Python with QGIS 
1. For geovisualizations, download the latest stable [QGIS 3.x version][3]

1. Use `qgis` in Python3:
   * Option 1: Define `C:\Program Files\QGIS 3.x\bin\python-qgis.bat` as Python interpreter with any IDE.
   * Option 2: Use Python Anaconda create a new environment with Anaconda Navigator. In that new environment, search for _qgis_ and install the package. _Note that installing _qgis_ in the base (root) environment will fail because of subversioning of packages used/incorporated in _qgis_, which are older than the ones installed in the regularly updated base environment._

WINDOWS: For installing additional packages required for running pydroscape to QGIS' `C:\Program Files\QGIS 3.x\bin\python-qgis.bat`, use the `OSGeo4W` Shell (hosts Python environments for QGIS):

 * Open OSGeo4W Shell (typical path: **C:\Program Files\QGIS 3.x\OSGeo4W.bat**)
 * In the OSGeo4W Shell type: curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
    If downloading **get-pip.py** fails (certificate errors often occur) do the following:
    * Download **get-pip.py** manually from [https://bootstrap.pypa.io/get-pip.py][5] to a local folder (e.g., **D:/temp/get-pip.py**)
    * Go to that folder in the OSGeo4W Shell (for example): `cd 'D:/temp/'`
 * Install the pip wheel in OSGeo4W Shell: `python-qgis get-pip.py`
 * Install required packages for `pydroscape` by typing subsequently in the OSGeo4W Shell:
    * `pip install openpyxl`
    * `pip install pandas`
    * `pip install numpy` (probably already existing)
    * `pip install matplolib` (probably already existing)

More information on running `qgis.core` in standalone Python scripts and troubleshooting with important `qgis` is provided on the [official QGIS website][4].

***

[1]: https://www.anaconda.com/distribution/
[2]: https://www.spyder-ide.org/
[3]: https://www.qgis.org/en/site/forusers/download.html
[4]: https://docs.qgis.org/3.4/en/docs/pyqgis_developer_cookbook/intro.html#python-applications
[5]: https://bootstrap.pypa.io/get-pip.py
[6]: https://www.jetbrains.com/pycharm/download/