# Introduction
A clock generator is used to distribute clock signals with low jitter to FPGA. 
The four distributing 50MHz clock signals are connected to the FPGA that are used for clocking the 
user logic. One distributing 25MHz clock signal is connected to HPS clock inputs, the other 
distributing 25MHz clock signal is connected to the clock input of Gigabit Ethernet Transceiver. 
Two distributing 24MHz clock signals are connected to clock inputs of USB Host/OTG PHY and 
USB Hub controller, respectively. Below is a diagram that shows the default frequencies of all of the external clocks going to the 
Cyclone V SoC FPGA.

![Block diagram](https://user-images.githubusercontent.com/59769533/213492709-adc507ac-169e-47ef-87f2-780d72139c8f.png)

Pin assignments for clock inputs are shown on picture below.

![Pin assignments](https://user-images.githubusercontent.com/59769533/213493413-212c9e21-2e17-4431-9481-5d436fc35484.png)

# Example of using internal 50 MHz clock
In this example we are using internal 50 MHz clock for making 1 Hz clock for led blinking code.
VHDL code for example is on picture below.

![VHDL code](https://user-images.githubusercontent.com/59769533/213496203-b91b7ffa-fe90-41ff-ac16-64042110d9f1.png)

In pin planner we just need to assignment 50 MHz clock pin to clk_i pin.

![Pin planner](https://user-images.githubusercontent.com/59769533/213497108-6c0faabc-666b-4e12-96ce-0c324e3f21f0.png)

# Making 12 MHz clock from 50 MHz clock

Steps to make 12 MHz clock from 50 MHz clock:
1. 50 MHz / 25 = 2 MHz
2. 2 MHz * 6 = 12 MHz

A clock signal of 12 MHz is required for the audio codec.