<p align="justify"> VUnit is an open source unit testing framework for VHDL/SystemVerilog released under the terms of Mozilla Public License, v. 2.0. It features the functionality needed to realize continuous and automated testing of your HDL code. VUnit doesn’t replace but rather complements traditional testing methodologies by supporting a “test early and often” approach through automation. </p>

# Installing

VUnit supports VHDL (93, 2002, 2008 and 2019), Verilog and (experimentally) SystemVerilog; and it is known to work on GNU/Linux, Windows and Mac OS; on x86, x64, armv7 and aarch64. Full VUnit functionality requires Python (3.6 or higher) and a simulator supported by the VUnit Python test runner. 
The first step is to download and install [Python](https://www.python.org/downloads/) and [ModelSim-Altera](https://www.intel.com/content/www/us/en/software-kit/750368/modelsim-intel-fpgas-standard-edition-software-version-18-1.html) simulator from their official site.

``` 
Note:  When installing Python, be sure to check the option for adding a system variable.
```
![win_installer](https://user-images.githubusercontent.com/116347913/214848762-b463d477-b50c-46bb-ae0f-b7f6934a0981.png)

After that, it is necessary to set the system variable for used simulator. In the Control Panel find and select *System* and in the Settings window, on the right side, click Advanced system settings. On the Advanced tab, click Environment Variables, then click New to create a new environment variable. Now, add ```VUNIT_MODELSIM_PATH``` and ```VUNIT_SIMULATOR```  environment variables. The described steps are shown in the image below. 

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

The top level Python script is typically named ```run.py```. This script is the entry point for executing VUnit. The script defines the location for each HDL source file in the project, the library that each source file belongs to, any external (pre-compiled) libraries, and special settings that may be required in order to compile or simulate the project source files. The [VUnit Python interface](https://vunit.github.io/py/ui.html#python-interface) is used to create and manipulate the VUnit project within the ```run.py``` file. The Python interface also supports running a test bench or test for many different combinations of generic values.

Example ```run.py``` file:
```
from vunit import VUnit

# Create VUnit instance by parsing command line arguments
vu = VUnit.from_argv()

# Create library 'lib'
lib = vu.add_library("lib")

# Add all files ending in .vhd in current working directory to library
lib.add_source_files("*.vhd")

# Run vunit function
vu.main()
```

## Configuration of VHDL Test Benches

Test benches are written using supporting libraries in [VHDL](https://vunit.github.io/user_guide.html#vhdl-test-benches) and SystemVerilog respectively. A test bench can in itself be a single unnamed test or contain multiple named test cases.

A minimal VUnit testbench looks like this:
```
library vunit_lib;
context vunit_lib.vunit_context;

entity tb_minimal is
  generic (runner_cfg : string := runner_cfg_default);
end entity;

architecture tb of tb_minimal is
begin
  test_runner : process
  begin
    test_runner_setup(runner, runner_cfg);
    check_equal(to_string(17), "17");
    test_runner_cleanup(runner);
  end process;
end architecture;
```
The VUnit functionality is located in the ```vunit_lib``` library and is included with the library and *context statements* in the first two lines. The ```runner_cfg``` generic is used to control the testbench from PR. Note that the generic **must** be named ```runner_cfg``` for the testbench to be recognized by PR (there is an exception which we’ll get to later). Every VUnit testbench has a main controlling process, and it’s labelled ```test_runner ``` in this example. The process starts by setting up VUnit using the ```test_runner_setup``` procedure with ```runner_cfg``` as the second parameter. ```runner``` is a globally defined signal used to synchronize activities internal to VUnit. The process ends with a call to the ```test_runner_cleanup``` procedure which will force the simulation to a stop. *Since the call to ```test_runner_cleanup``` ends the simulation you’ll need to execute your test code before that*. You can put the test code directly between ```test_runner_setup``` and ```test_runner_cleanup``` or you can simply use that region to trigger and wait for test activities performed elsewhere (for example in other processes) or you can mix those strategies. In this case the test code is in the same process and it uses the ```check_equal``` procedure from the [check library](https://vunit.github.io/check/user_guide.html).

We start the testing process by opening a CMD terminal in the test environment by running the following command:
``` python run.py```


More informations and examples of VUnit Framework you can find [here](https://vunit.github.io/user_guide.html#).

## Example of working with VUnit

Following example demonstrates multiplication of two 8-bit numbers. Python code below, in script ```run.py``` is as follows: 

```
from pathlib import Path
from vunit import VUnit

# Create VUnit instance by parsing command line arguments
vu = VUnit.from_argv()
SRC_PATH = Path(__file__).parent / "src"

vu.add_library("multiplier_lib").add_source_files(SRC_PATH / "*.vhd")
vu.add_library("tb_multipier_lib").add_source_files(SRC_PATH / "test" / "*.vhd")

# Run vunit function
vu.main()
```
Some of the code lines we're already familiar with from the previous text, but as we can see in this example there's a folder ```src```, where entity and architecture of circuit are placed and in folder ```test``` testbench written in VUnit. Testbench for this circuit must include an instantiated component by including its library, entity name and mapping of corresponding signals.

 As the part of VUnit testbench below demonstrates, there is only one testing case which uses ```check_equal``` procedure, that returns true if the left and right  passed values ​​are equal.

```
  test_runner : process
  begin
    test_runner_setup(runner, runner_cfg);

      -- Put common test case setup code here
    for i in 0 to 255 loop -- 16 multiplier values
      A_i <= std_logic_vector(to_unsigned(i,8));
      for j in 1 to 255 loop -- 16 multiplicand values
        B_i <= std_logic_vector(to_unsigned(j,8));
        wait for 10 ns;
        check_equal(RES_o, std_logic_vector(unsigned(A_i)*unsigned(B_i)));
        wait for 10 ns;
      end loop;
    end loop;
    info("Testing for all the values is done.");
    test_runner_cleanup(runner);
```
Results of testing process in the following picture show how test case has successfully passed:

<img width="559" alt="Screenshot 2023-01-26 232908" src="https://user-images.githubusercontent.com/116280871/214971284-eaf9a4bb-aaa1-4814-8fde-09e0ed511d71.png">

In addition to previously configured Modelsim simulator, to get visual representation of signals we can use the following  command 
```python run.py -g```. It is possible also to add other name arguments, as shown [here](https://vunit.github.io/cli.html).
 

