### Install python for Windows
* Download and run executable: [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/) (Windows x86-64 executable installer)
* Choose customized installation and make sure Python is added to the Path
* Check whether it works: `python` in cmd

### Install sqlite
* Download Precompiled Binaries for Windows: [https://www.sqlite.org/download.html](https://www.sqlite.org/download.html)
    * sqlite-dll-win64-x64-3330000.zip
    * sqlite-tools-win32-x86-3330000.zip
* Unzip / extract both zip files
* Create sqlite folder in `C:/`
* Add as system variable -> Advanced system settings -> System variables -> Path -> edit -> new -> `C:\sqlite`
* Check whether it works: `sqlite3` in cmd

### Install ACQDIV package
* Download and extract zip file or clone the repository
* Create virtual environment: `python -m venv venv`
* Activate environment: `venv/Scripts/activate.bat`
* Install dependencies: `pip install -r requirements.txt`
* Run pipeline as described in the README: [https://github.com/acqdiv/acqdiv/blob/master/README.md#create-the-database](https://github.com/acqdiv/acqdiv/blob/master/README.md#create-the-database)

### Install sqlite browser [Optional]
* https://sqlitebrowser.org/dl/

### Get R object [Optional]
* Install R: [https://cran.r-project.org/mirrors.html](https://cran.r-project.org/mirrors.html)
* Add R to Path: Environment variables -> user variables -> Path -> edit -> new -> "C:\Program Files\R\R-4.0.2\bin" 
* Install dependencies:
```
R
install.packages("RSQLite")
install.packages("rlang")
```
* Navigate to `\src\acqdiv\database`
* Run R script: `Rscript sqlite_to_r.R \absolute\path\to\sqlite-DB`

