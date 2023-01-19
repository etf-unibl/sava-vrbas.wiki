# FIRST THINGS FIRST - WHAT IS CODEC?

<p align="justify">In realization of this project we're about to use DE1-SoC hardware platform, built around Altera System-on-Chip (SoC) FPGA, shown below. Since we'll be dealing with audio signal processing, we should get more into contents of this platform that will help us get through. So, next step will be getting more about audio Codec.
<p align="justify"> An audio Codec (enCOder-DECoder)  is a digital electronic device that aids in the compression and decompression of a digital audio data stream. In case of audio, it compresses the file for transmission and decompresses the received files upon playback. The DE1-SoC board offers high-quality 24-bit audio via the Wolfson WM8731 audio CODEC. 

<br />
<br />
<p align="center">
<img width="614x727"  src="https://user-images.githubusercontent.com/116280871/213307668-2483c459-7719-4610-bf5e-513ed208aac3.png"
>

# INPUT-OUTPUT
## LINE INPUT

<p align="justify">The WM8731/L provides Left and Right channel line inputs (RLINEIN and LLINEIN). The inputs are high impedance and low capacitance, thus ideally suited to receiving line level signals from external hi-fi or audio equipment. Both line inputs include independent programmable volume level adjustments and ADC input mute. As in following topic with Microphone Input, the ADC Full Scale input is 1.0V rms at AVDD = 3.3 volts. Any voltage greater than full scale will possibly overload the ADC and cause distortion.

<br />
<p align="center">
<img width="614x727" src="https://user-images.githubusercontent.com/116280871/213558976-fe3321a0-a20f-4e5f-8516-f9da3c451999.png">
<br />

<p align="justify">Following table gives insight into Line Input Software Control and setting option.

<br />
<p align="center">
<img width="614x727" src="https://user-images.githubusercontent.com/116280871/213559350-35e4a7ee-dc1f-453a-9d9d-b4e95ab73737.png">
<br />

## MICROPHONE INPUT

<p align="justify"> MICIN is a high impedance, low capacitance input suitable for connection to a wide range of monophonic microphones of different dynamics and sensitivities. The MICIN includes programmable volume adjustments and a mute function.
<br />
<p align="center">
<img width="614x727" src="https://user-images.githubusercontent.com/116280871/213565809-fc3bbb38-9325-4271-a025-f00afa6159a3.png">
<br />

<br />
<p align="center">
<img width="614x727" src="https://user-images.githubusercontent.com/116280871/213574071-0d91a791-6d06-4435-93aa-f8cd2ea03445.png">
<br />

<p align="justify"> Note that the Microphone Mute only mutes the input to the ADC, this will still allow the Microphone Input signal to pass to the line output in Sidetone Mode. 

## MIC-IN OR LINE-IN?
<p align="justify">As previously mentioned, the input of audio Codec can be selected from either the Line Input or the Microphone input. The two channels cannot be selected independently. The WM8731 uses a multi-bit oversampled sigma-delta ADC and a  single channel of the ADC is illustrated at the picture below, with following ADC software control table on how to select one of the channels :

<br />
<p align="center">
<img width="614x727"  src="https://user-images.githubusercontent.com/116280871/213551231-c5cbf841-1214-4586-8929-8b829f4bd21d.png">
<br />


<br />
<p align="center">
<img width="614x727" src="https://user-images.githubusercontent.com/116280871/213552921-2c89b79e-b801-4eda-a70c-38c4e168bb6f.png">
<br />


<p align="justify">The digital data from the ADC is fed for signal processing to the ADC Filters, which perform true 24 bit signal processing to convert the raw multi-bit oversampled data  from the ADC to the correct sampling frequency to be output on the digital audio interface.

## LINE OUTPUT
<p align="justify"> The WM8731/L provides two low impedance line outputs LLINEOUT and RLINEOUT,  available at a line output level and are not level 
adjustable in the analogue domain. Also, WM8731 provides stereo headphone output available on LHPOUT and RHPOUTA. As picture below shows, the DAC output, Line Input and microphone are summed into the Line Output. In DAC mode only the output from the DAC is routed to the line outputs. In Bypass mode the Line Input is summed into the Line Outputs. In Side Tone mode the Microphone Input is summed into the Line Output. These features can be used for either over-dubbing or, if the DAC is muted, as a pure analogue bypass or Side Tone feature, so avoiding any digital signal processing.

<br />
<p align="center">
<img width="614x727" src="https://user-images.githubusercontent.com/116280871/213579922-adf5fbff-31c6-4d8a-abbf-1296027e32b7.png">
<br />

<br />
<p align="center">
<img width="614x727" src="https://user-images.githubusercontent.com/116280871/213580830-2661ed1b-afa6-4bc2-a857-16f41c3ff87d.png">
<br />








