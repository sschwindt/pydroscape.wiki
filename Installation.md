[Python Anaconda (3.x)][1] and the [Spyder IDE][2] are recommended for `pydroscape`.

1. Clone pydroscape (or download as zip / tar.bz file).

 * Open Git Bash (Windows) or Terminal (Linux or Mac)
 * `cd` to the target directory (e.g., on Windows, `D:/python_utils/`):
    ```
    cd 'D:/python_utils/'
    git clone https://github.com/sschwindt/pydroscape
    cd pydroscape/
    ```

2. Locate and load Python

 * If not yet installed: Install [Python3](https://www.python.org/downloads/), [Git](https://git-scm.com/download/win) and a text editor of your choice.
 * Windows: Add Python the [System Paths](https://www.pythoncentral.io/add-python-to-path-python-is-not-recognized-as-an-internal-or-external-command/)
 * Open Python3 (either in via Terminal or start manually)

3. Install dependencies (basic required packages -- may be skipped)
    ```
    pip install -r requirements.txt
    ```

4. Navigate to the `pydroscape` installation folder and `import` the package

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

5. Use `pydroscape` functions (`pye.e_...` see following pages)


[1]: https://www.anaconda.com/distribution/
[2]: https://www.spyder-ide.org/