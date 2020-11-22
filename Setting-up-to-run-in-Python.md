### 1. Start by cloning the main repository:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`$ git clone https://github.com/crlsmmns/ensemblx.git`

### 2. Open `conda-requirements.txt` and look at the instructions in the header of the file:
```
# This file may be used to create an environment using:
# $ conda create --name <env> --file <this file>
# platform: win-64
# To add writing to *.xls files run `$ conda install --name <env> -c conda-forge xlwt=1.3.0`
# To add reading and writing of *.ods files run `$ conda install --name <env> -c conda-forge odfpy=1.4.1`
# To add pyinstaller for packaging as executable run:
# `$ pip install https://github.com/pyinstaller/pyinstaller/tarball/develop` (here version 4.2.dev0)
```
### 3. Run `conda create --name <env> --file <this file>` to download the main dependencies.
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For example: `conda create --name packageensemblx --file conda-requirements.txt`

### 4. In order to write to the `*.xls` file format, the xlwt package needs to be installed from conda-forge:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Run: `$ conda install --name <env> -c conda-forge xlwt=1.3.0`
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For example: `$ conda install --name packageensemblx -c conda-forge xlwt=1.3.0`
### 5. In order to read and write with the `*.ods` file format from OpenOffice, the odfpy package needs to be installed from conda-forge:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Run: `$ conda install --name <env> -c conda-forge odfpy=1.4.1`
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For example: `$ conda install --name packageensemblx  -c conda-forge odfpy=1.4.1`
### 6. In order to package EnsemblX into an executable program, pyinstaller needs to be installed. Here I've used the most recent development version (4.2.dev0) directly from GitHub:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Run: `$ pip install https://github.com/pyinstaller/pyinstaller/tarball/develop`
### 7. The conda environment should now have all dependencies for all features implemented in EnsemblX v2.0.0.

