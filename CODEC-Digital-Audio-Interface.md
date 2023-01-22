Digital audio interface is used to connect CODEC with FPGA. In order to assure that kind of connection we will be using I2S protocol.

WM8731/L may be operated in either one of the 4 offered audio interface modes. These are:
* Right justified
* Left justified
* I2S
* DSP mode

In this case we will be using I2S, and CODEC is considered as a SLAVE.

<br />
<p align="center">
<img width="914x927" src="https://user-images.githubusercontent.com/116347913/213934144-9abdf5e8-a97d-420f-b684-210b076cb73d.png">
<br />
<br />](https://user-images.githubusercontent.com/116347913/213934115-156bf43f-8fdf-4420-9a48-dd51df94b454.png)

<p align="justify">The digital audio interface takes the data from the internal ADC digital filter and places it on the
ADCDAT output. ADCDAT is the formatted digital audio data stream output from the ADC digital
filters with left and right channels multiplexed together. ADCLRC is an alignment clock that controls
whether Left or Right channel data is present on the ADCDAT lines. ADCDAT and ADCLRC are
synchronous with the BCLK signal with each data bit transition signified by a BCLK high to low
transition. BCLK maybe an input or an output dependent on whether the device is in master or slave
mode. 

<p align="justify">The digital audio interface also receives the digital audio data for the internal DAC digital filters on the
DACDAT input. DACDAT is the formatted digital audio data stream output to the DAC digital filters
with left and right channels multiplexed together. DACLRC is an alignment clock that controls
whether Left or Right channel data is present on DACDAT. DACDAT and DACLRC are synchronous
with the BCLK signal with each data bit transition signified by a BCLK high to low transition. DACDAT
is always an input. BCLK and DACLRC are either outputs or inputs depending whether the device is
in master or slave mode.
I2S mode is where the MSB is available on the 2nd rising edge of BCLK following a DACLRC or
ADCLRC transition.

<br />
<p align="center">
<img src="https://user-images.githubusercontent.com/116347913/213934115-156bf43f-8fdf-4420-9a48-dd51df94b454.png">
<br />
<br />

<p align="justify">To prevent any communication problems from arising across the Digital Audio Interface the Audio
Interface is disabled (tristate with weak 100k pulldown). Once the Audio Interface and the Sampling
Control has been programmed it is activated by setting the ACTIVE bit under Software Control. 

<br />
<p align="center">
<img src="https://user-images.githubusercontent.com/116347913/213934479-0c3ef5e5-75d9-4d5f-ac58-01740b244f50.png">
<br />
<br />


# Reading data from CODEC and writing to CODEC

<br />
<p align="center">
<img src="https://user-images.githubusercontent.com/116347913/213939530-131bde96-eb3b-4198-a4f9-ce1cc9920940.png">
<br />
<br />

<p align="justify">Picture above represents block diagram for I2S communication between CODEC and FPGA. On the left side is RX, where the data from ADC (ADCDAT) is written to shift register and later registered in parallel into two FIFO buffers (depending  whether channel is left or right). Next stage is processing of the signal, which is later on read from buffers, entered into shift register and  then transmitted back to CODEC via TX (DACDAT). 

Following I2S protocol connotation, signals ADCLRC and DACLRC correspond to WS (Word Select) and BCLK to SCK (Serial Clock).
