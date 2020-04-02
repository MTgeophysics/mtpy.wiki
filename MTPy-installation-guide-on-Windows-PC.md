# Installation (02-04-2020)

## Windows

This guide will explain how to install MTPY on a Windows system using Anaconda and Python 3.7.

* Install Anaconda Python 3.7 from https://www.anaconda.com/distribution/

### Using Anaconda GUI

#### Creating a new environment

* After installing Anaconda, open the Anaconda Navigator app
* In the left sidebar, select **Environments**, then at the bottom of the window select **Create**
* Give your new environment a suitable name and select Python 3.7 as the package, then press the green **Create** button to confirm:

![](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/updated_install/1_anaconda_environment.PNG)

#### Installing packages

* Select the environment you have created from the list of available environments
* In the packages window to the right, select **Not installed** from the drop down and enter **gdal** in the search field
* Select the checkboxes next to **gdal** and **libgdal**, then click the **Apply** button in the lower right corner
* A window will display confirming dependencies to install, click **Apply**
* Repeat the process for the following additional packages:
  * **geopandas**
  * **netcdf4**
  * **pyyaml**

![](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/updated_install/2_install_gdal.PNG)

#### Installing obspy

* For the next step, click the arrow next to your environment name select **Open Terminal**

![](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/updated_install/3_open_terminal.png)

* You are now in a command prompt with your created Python environment active
* Run the command `pip install obspy`

#### Installing mtpy

mtpy can be installed from PyPi using pip, or the latest development version can be cloned from GitHub

##### PyPi install

* In the same terminal where you installed obspy, run the command `pip install mtpy`

##### GitHub install

This can be completed in the Anaconda terminal, or your preferred Windows git client (e.g. git bash)
* Change directory to the location where you want the mtpy code to be cloned to
  * The Anaconda terminal is a Windows command prompt, so type `DRIVE_LETTER:` to change to the appropriate drive and
    `cd path\to\directory` to change directories.
* Run the command `git clone https://www.github.com/MTgeophysics/mtpy`
* Once cloned, move into the cloned mtpy directory with `cd mtpy`
* Run the command `pip install .`
  * This command installs the mtpy code as a package in your created Python environment

#### Run mtpy in desired app

Now that mtpy has been installed into your environment, you can launch applications from Anaconda Navigator from within this environment and they will have access to mtpy.

* Click **Home** on the left sidebar of Anaconda Navigator
* In the **Applications on** drop down menu, select your created environment
* Install and launch your desired software

![](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/updated_install/4_install_desired_app.png)

For example, you can run mtpy in Spyder through Anaconda Navigator:

![](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/updated_install/5_success_with_spyder.png)

*Note: if you have previously used mtpy with Windows, you may be used to putting `os.chdir('/path/to/mtpy')` in your scripts. Now that mtpy is installed as a package in your environment, you no longer need to do this. So long as you launch your application using the created environment, you can `import mtpy` like any other package without changing directory.*

### Using Anaconda Prompt

If you are comfortable using a terminal, the installation can also be completed without using a GUI.

* Open Anaconda Prompt
* Create a new environment using `conda create --name mtpy`
* Activate the environment using `conda activate mtpy`
* Install required packages:
  * `conda install gdal libgdal geopandas netcdf4 pyyaml`
  * `pip install obspy`
* Install mtpy via PyPi or GitHub using the instructions in the GUI section

## Updating mtpy

### PyPi
* Open an Anaconda Prompt in your mtpy environment
* Run the command `pip install -U mtpy`

### GitHub
* Open an Anaconda Prompt in your mtpy environment (or your preferred git client, but ensure your mtpy environment
  is active).
* Change directory to the **mtpy** directory containing the mtpy code
* Checkout the desired branch with `git pull origin <branch-name>` (e.g. `git checkout develop`)
* Run the command `git pull origin <branch-name>`
  * If you have local changes that are preventing you from switching branches or pulling new code, and you wish to keep them, first run `git stash`. This will stash your changes and clean your working directory. Once you have changed branches and updated the code, you can recover your changes using `git stash pop`, which will reapply them.
  * If you don't mind losing the changes, run `git checkout -- .` to revert your changes and then checkout and pull the new code.
* Reinstall mtpy by running the command `pip install .`
  * Tip: if you are frequently pulling code changes, or making your own changes to mtpy, then install with `pip install -e .`. The `-e` tells pip to install in *editable* mode, so changes will automatically be incorporated into the package without having to reinstall after every change.

## Linux

These instructions have been tested with Ubuntu 18.04. If you are using a different distribution, the name of your package manager may be different as well as available package versions. 

mtpy can be installed on Linux with or without Anaconda. If you're unsure, it's best to use Anaconda as it will handle OS dependencies for you.

### Using Anaconda GUI

If you use a GUI desktop environment with your Linux OS, then you can download Anaconda for your OS (https://www.anaconda.com/distribution/) and follow the **Anaconda GUI** instructions above.

### Using Anaconda in the terminal

#### Install Anaconda and setup environment

If you are running Ubuntu server or prefer to use the terminal, follow these instructions:
* Visit https://repo.anaconda.com/archive/ to find the latest or desired Linux install script (e.g. *Anaconda3-2020.02-Linux-x86_64.sh*)
* Download the script with `curl -O https://repo.anaconda.com/archive/Anaconda3-2020.02-Linux-x86_64.sh` (substituting the script for your desired version)
* Run the script with `./Anaconda3-2020.02-Linux-x86_64.sh` and follow the prompts
* Create a new environment using `conda create --name mtpy`
* Activate the environment using `conda activate mtpy`
* Install required packages:
  * `conda install gdal libgdal geopandas netcdf4 pyyaml`
  * `pip install obspy`

#### Install mtpy

##### PyPi install

* Run the command `pip install mtpy`

##### GitHub install

* Change directory to the location where you want the mtpy code to be cloned to
* Run the command `git clone https://www.github.com/MTgeophysics/mtpy`
* Once cloned, move into the cloned mtpy directory with `cd mtpy`
* Run the command `pip install .`
  * This command installs the mtpy code as a package in your created Python environment

### Install without Anaconda

If you prefer to manage your own Python environments and packages, mtpy can be installed without Anaconda.

#### Install Python 3.7

You can choose to install Python 3.7 from source, or follow these instructions to install from the *deadsnakes* ppa:

* `sudo apt update`
* `sudo apt install software-properties-common`
* `sudo add-apt-repository ppa:deadsnakes/ppa`
  * This command adds the *deadsnakes* repository to your package manager. This repository maintains versions of Python for Ubuntu that aren't available by default.
* `sudo apt install python3.7`

#### Install GDAL and gcc
* `sudo apt install gdal-bin`
* `sudo apt install libgdal-dev`
* `sudo apt install build-essential`
  * This will install gcc, required for building some of mtpy's Python dependencies
* Add GDAL to your `CPLUS_INCLUDE_PATH` and `C_INCLUDE_PATH`
  * `export CPLUS_INCLUDE_PATH=/usr/include/gdal:$CPLUS_INCLUDE_PATH`
  * `export C_INCLUDE_PATH=/usr/include/gdal:$C_INCLUDE_PATH`
    * Add these commands to your `.bashrc` so they are automatically applied when you start a new shell

#### Create and setup virtual environment

* Change directory to where you want your mtpy Python virtual environment to exist
* Create the environment using `python3.7 -m venv mtpy`
* Activate the environment using `source mtpy/bin/activate`
* Upgrade pip and setuptools with `pip install -U pip setuptools`
* Install dependencies:
  * `pip install geopandas netcdf4 obspy pyyaml gdal`

#### Install mtpy

##### PyPi install

* Run the command `pip install mtpy`

##### GitHub install

* Change directory to the location where you want the mtpy code to be cloned to
* Run the command `git clone https://www.github.com/MTgeophysics/mtpy`
* Once cloned, move into the cloned mtpy directory with `cd mtpy`
* Run the command `pip install .`
  * This command installs the mtpy code as a package in your created Python environment

#### Updating mtpy

Follow the **Updating mtpy** instructions in the Windows section above. You can use an Anaconda Prompt if you are running Anaconda Navigator, or substitute its use with your Linux terminal (ensure your mtpy environment is active!).

# Guide to install and setup MTPy (Legacy)

The purpose of this doc is to provide a guidance to install MTPy software environment in Windows PC

MTPy package can run in any Python2.7 as a long as suitable dependency packages are installed.
However, we recommend the following:
* use anaconda Python2 distribution, which is freely available.  
* use git-bash for Windows PC, as it is very similar to Linux bash, and much easier to use than Windows command.
* install all necessary software into one directory, let's say, C:/mtpywin,
so that it would NOT interfere with other software installations on your PC.

No administration privilege is required. A standard user can install these software packages.

It is advised that the software be installed in C-drive for IO performance, 
even though you can choose to install into an external drive, such as USB.
All you need is enough free disk space, at least 5 GB.
(If older versions of anaconda installed, consider to remove them to free up disk space)

## Preparation
1.  create a directory/folder named mtpywin on C-drive
1.  download anaconda2 (Python 2.7) from continuum website: https://www.anaconda.com/download/
1.  download git-bash installer from: https://gitforwindows.org/  or  https://git-scm.com/downloads 



## Install Git bash

run the Git installer to go through the installation process, use mostly default option, but customized option below:

![git bash setup 1](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/git-bash-setup1.png)

![git bash setup 2](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/git-bash-setup2.png)

![git bash setup 1](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/git-bash-setup3.png)


## Install anaconda python

Click to run the Anaconda2 installer 

(This may take a while, more than 10 minutes to complete. Go for a coffee, or wait patiently until it finished successfully.)

use mostly default option, but customized option below:

![set up anaconda 1](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/anaconda2-setup1.png)

![set up anaconda 2](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/anaconda2-setup2.png)

![set up anaconda 3](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/anaconda2-setup3.png)

## Configuration

modify the file  C:/mtpywin/Git/etc/bash.bashrc

append the following lines to your bash.bashrc file

> PACK_ROOT=/c/mtpywin  # change this according to where you install /d/mtpywin

> export PATH=$PACK_ROOT/anaconda2:$PACK_ROOT/anaconda2/Scripts:$PACK_ROOT/anaconda2/Library/bin:$PATH

> export MATPLOTLIBRC=$PACK_ROOT/anaconda2/etc/

> export PYTHONPATH=$PACK_ROOT/mtpy

> export GDAL_DATA=$PACK_ROOT/anaconda2/Library/share/gdal

> export MTPY_ROOT=$PACK_ROOT/mtpy

> eval "cd $MTPY_ROOT"



Once the above steps are tested successful, you are ready to get mtpy and test run it.

open a terminal git-bash

cd /c/mtpywin

git clone https://github.com/MTgeophysics/mtpy.git

cd mtpy

### run script to install dependency packages  
If network connection has issue, you may need to configure https_proxy in  the file $HOME/.condarc

bin/install_required_packages.bash

###  Optional step: override your existing matplotlibrc file  to make matplotlib works

cp doc/config/matplotlibrc  /c/mtpywin/anaconda2/etc/

## Testing the installation

click the executable c:/mtpywin/Git/git-bash.exe (Alternatively click its desktop shortcut if created.)

Enter the following commands

python -V

git --version

This should show what you installed.
do not be confused with older versions that might have been installed before.

Optionally, you can now configure you git bash terminal's look-and-feel through the manual option. See the example terminal look and feel below:

![git bash option](https://github.com/MTgeophysics/mtpy/blob/develop/docs/images/git-bash-terminal-example1.png)

Finally run the following script in the mtpy directory:

bin/check_mtpy_env.bash