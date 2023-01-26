<p align="justify"> VUnit is an open source unit testing framework for VHDL/SystemVerilog released under the terms of Mozilla Public License, v. 2.0. It features the functionality needed to realize continuous and automated testing of your HDL code. VUnit doesn’t replace but rather complements traditional testing methodologies by supporting a “test early and often” approach through automation. </p>

# Installing

VUnit supports VHDL (93, 2002, 2008 and 2019), Verilog and (experimentally) SystemVerilog; and it is known to work on GNU/Linux, Windows and Mac OS; on x86, x64, armv7 and aarch64. Full VUnit functionality requires Python (3.6 or higher) and a simulator supported by the VUnit Python test runner. 
The first step is to download and install [Python](https://www.python.org/downloads/) and [ModelSim-Altera](https://www.intel.com/content/www/us/en/software-kit/750368/modelsim-intel-fpgas-standard-edition-software-version-18-1.html) simulator from their official site.

``` 
Note:  When installing Python, be sure to check the option for adding a system variable.
```
![win_installer](https://user-images.githubusercontent.com/116347913/214848762-b463d477-b50c-46bb-ae0f-b7f6934a0981.png)

After that, it is necessary to set the system variable for used simulator. In the Control Panel find and select *System* and in the Settings window, on the right side, click Advanced system settings. On the Advanced tab, click Environment Variables, then click New to create a new environment variable. Now, add ```VUNIT_MODELSIM_PATH``` and ```VUNIT_SIMULATOR`` environment variables. The described steps are shown in the image below. 

![Screenshot 2023-01-26 144758](https://user-images.githubusercontent.com/116347913/214853393-cf1fb353-f0b6-4ba6-bf18-10d11500f779.png)

Next step is cloning VUnit Git repository on GitHub and installing it with next command:
```
> git clone https://github.com/VUnit/vunit.git
> cd vunit

> python setup.py develop
or
> pip install -e .
```
You can find other installation methods [here](https://vunit.github.io/installing.html).

# Introduction

VUnit is invoked by a user-defined project specified in a Python script. At minimum, a VUnit project consists of a set of HDL source files mapped to libraries. The project serves as single point of entry for compiling and running all tests within an HDL project.

## Python script

The top level Python script is typically named ```run.py```. This script is the entry point for executing VUnit. The script defines the location for each HDL source file in the project, the library that each source file belongs to, any external (pre-compiled) libraries, and special settings that may be required in order to compile or simulate the project source files. The [VUnit Python interface](https://vunit.github.io/py/ui.html#python-interface) is used to create and manipulate the VUnit project within the ```run.py``` file.
 

