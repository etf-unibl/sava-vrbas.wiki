Digital audio interface is used to connect CODEC with FPGA. In order to assure that kind of connection we will be using I2S protocol.

WM8731/L may be operated in either one of the 4 offered audio interface modes. These are:
* Right justified
* Left justified
* I2S
* DSP mode

In this case we will be using I2S, and CODEC is considered as a SLAVE.

![Screenshot 2023-01-22 192942](https://user-images.githubusercontent.com/116347913/213934144-9abdf5e8-a97d-420f-b684-210b076cb73d.png)


The digital audio interface takes the data from the internal ADC digital filter and places it on the
ADCDAT output. ADCDAT is the formatted digital audio data stream output from the ADC digital
filters with left and right channels multiplexed together. ADCLRC is an alignment clock that controls
whether Left or Right channel data is present on the ADCDAT lines. ADCDAT and ADCLRC are
synchronous with the BCLK signal with each data bit transition signified by a BCLK high to low
transition. BCLK maybe an input or an output dependent on whether the device is in master or slave
mode. 
The digital audio interface also receives the digital audio data for the internal DAC digital filters on the
DACDAT input. DACDAT is the formatted digital audio data stream output to the DAC digital filters
with left and right channels multiplexed together. DACLRC is an alignment clock that controls
whether Left or Right channel data is present on DACDAT. DACDAT and DACLRC are synchronous
with the BCLK signal with each data bit transition signified by a BCLK high to low transition. DACDAT
is always an input. BCLK and DACLRC are either outputs or inputs depending whether the device is
in master or slave mode.
I2S mode is where the MSB is available on the 2nd rising edge of BCLK following a DACLRC or
ADCLRC transition.
![i2smode](https://user-images.githubusercontent.com/116347913/213934115-156bf43f-8fdf-4420-9a48-dd51df94b454.png)

To prevent any communication problems from arising across the Digital Audio Interface the Audio
Interface is disabled (tristate with weak 100k pulldown). Once the Audio Interface and the Sampling
Control has been programmed it is activated by setting the ACTIVE bit under Software Control. 

![Screenshot 2023-01-22 195700](https://user-images.githubusercontent.com/116347913/213934479-0c3ef5e5-75d9-4d5f-ac58-01740b244f50.png)


