# FIRST THINGS FIRST - WHAT IS CODEC?

<p align="justify">In realization of this project we're about to use DE1-SoC hardware platform, built around Altera System-on-Chip (SoC) FPGA, shown below. Since we'll be dealing with audio signal processing, we should get more into contents of this platform that will help us get through. So, next step will be getting more about audio Codec.
<p align="justify"> An audio Codec (enCOder-DECoder)  is a digital electronic device that aids in the compression and decompression of a digital audio data stream. In case of audio, it compresses the file for transmission and decompresses the received files upon playback. The DE1-SoC board offers high-quality 24-bit audio via the Wolfson WM8731 audio CODEC. 

<br />
<br />
<p align="center">
<img width="614x727"  src="https://user-images.githubusercontent.com/116280871/213307668-2483c459-7719-4610-bf5e-513ed208aac3.png"
>

# ARCHITECTURE OVERVIEW
###  Schematic Overview

<p align="justify"> Briefly about the inputs to CODEC - as we can see on this Schematic Diagram, this chip supports microphone-in and line-in ports (to on-board ADC) and line-out ports (or headphone outputs from on-board DAC), in following picture marked as jacks J1, J2 and J3, respectively. With adjustable sample rate from 8 kHz to 96 kHz, the WM8731 is controlled via serial I2C bus, which is connected to Cyclone V SoC FPGA through an I2C multiplexer. More about I2C protocol specification  is discussed in another Wiki page. 

<br />
<p align="center">
<img width="614x727"  src="https://user-images.githubusercontent.com/116280871/213311255-d9592baf-5dde-41e5-bc4a-26f5258e1700.png"
>

<p align="justify">In order to specify  source input in our project there's a set of 10 slide switches on DE1-SoC we should keep in mind (from left to right, those switches're named as SW10-SW0). In the picture below, switch SW0 is being used to specify the recording source to be Line-in or MIC-In. When in DOWN-position, audio is from MIC-In, otherwise Line-in. Other switches're used to specify the recording sample rate such as 8K, 32K, 44.1K, 48K and 96K (SW3, SW4, SW5).

<br />
<br />
<p align="center">
<img width="714x827"  src="https://user-images.githubusercontent.com/116280871/213299270-e5ef0153-c845-41e3-b443-168f59a911a2.png">
<br />
<br />

<p align="justify">Before we continue analyzing Codec input and output, it's good to mention some differences between audio signals that can be brought to our Wolfson WM8731 audio CODEC, more precisely  MIC-In and Line-In. There's something called line level, and by that we think of specified strength of an audio signal used to transmit analog sound between audio components. As opposed to line level, there are weaker audio signals, such as those from microphones and stronger signals, such as those used to drive headphones and loudspeakers. A line input level signal typically has a voltage ranging from 0.3 to 2 Volts, while microphone input level signal is more often in the range from 5 to 50 mV. Line level input and mic input cannot be used interchangeably, because in order to bring up mic level signals to line level, there must be used a preamp  or a mixer to boost microphone input level.

<p align="justify">Output of CODEC  represents Digital Audio Interface or a connection to FPGA chip. As the table of pin assignments below shows, data transmission can  be  performed from CODEC to FPGA, but also from FPGA to CODEC. More about this topic will be discussed in following pages. 

<br />
<br />
<p align="center">
<img width="714x827"  src="https://user-images.githubusercontent.com/116280871/213321379-f47c4d65-dc7f-4484-b8e0-45b694e6e582.png">
<br />
<br />


