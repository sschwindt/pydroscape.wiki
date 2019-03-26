1. Clone pydroscape (or download as zip / tar.bz file). For cloning the repository:
 ** Open Git Bash (Windows) or Terminal (Linux or Mac)
 ** `cd` to the target directory (e.g., `D:/Python_Utils/`):
    ```
    cd 'D:/Python_Utils/'
    git clone https://github.com/sschwindt/pydroscape
    cd pydroscape/
    ```
2. Locate and load Python
 ** If not yet installed: Install [Python3](https://www.python.org/downloads/), [Git](https://git-scm.com/download/win) and a text editor of your choice.
 ** Windows: Add Python the [System Paths](https://www.pythoncentral.io/add-python-to-path-python-is-not-recognized-as-an-internal-or-external-command/)
 ** Open Python3 (either in via Terminal or start manually)

3. Install dependencies (basic required packages -- may be skipped)
    ```
    pip install -r requirements.txt
    ```

4. Navigate to the `pydroscape` installation folder and import the package
 ** Terminal:
    ```
    cd 'D:/Python_Utils/'
    python
    >>> import pydroscape as pye
    ```
 ** In Python:
    ```
    import os
    sys.path.append('D:/Python_Utils/')
    >>> import pydroscape as pye
    ```

5. Use `pydroscape` functions (`pye.e_...` see following pages)



