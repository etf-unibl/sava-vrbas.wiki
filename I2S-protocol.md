# INTRODUCTION TO I2S COMMUNICATION

<p align="justify"> I2S or Inter-IC Sound protocol is a protocol used to transmit digital audio data from one device to another device. This protocol transmits PCM (pulse-code modulated) audio data from one IC to another within an electronic device and it has at least three lines: the bit clock (SCK), the word select (WS) and a data line (SD). Word select is used to specify which of the stereo channel, left or right, the data should be sent to.

# CONFIGURATIONS & HOW I2S WORKS
## I2S NETWORK

<br />
<br />
<p align="center">
<img width="914x927"  src="https://user-images.githubusercontent.com/116280871/213452338-6696ea6b-66ba-463c-8008-3f78ccb4f61d.png">
<br />
<br />

<p align="justify">When multiple I2S components are connected to each other, that is called an I2S network. The component of this network includes different names & also different functions. So, the diagram above shows 3 different networks.

<p align="justify"> In the first diagram, the transmitter (TX) is the master so it controls the SCK (serial clock) & WS (word select) lines. In the second diagram, the receiver (RX) is the master. So both the SCK & WS lines start from the receiver & the transmitter ends. In the third diagram, an exterior controller is connected to the nodes within the network which works like the master device. So this device generates the SCK & WS. In the above-all I2S networks, there is only a single master device available and many other components that transmit or receive sound data. In I2S any device can be the master by providing the clock signal.

## TIMING DIAGRAM

<br />
<br />
<p align="center">
<img width="914x927" src="https://user-images.githubusercontent.com/116280871/213453702-d832cd90-56fa-4aa5-8058-df373dee11df.png">
<br />
<br />

### SCK

<p align="justify">In the above diagram, the serial clock  is  first line of the I2S protocol which is also known as BCLK or bit clock line, used to obtain the data on a similar cycle and has a Frequency = Sample Rate * Bits for each channel * number of channels. 

### WS

<p align="justify"> In the I2S communication protocol, the WS or word select is the line which is also known as FS (Frame Select) wire that separates <p the right or left channel. The word select line indicates the channel being transmitted:
<p align="justify">• WS = 0; channel 1 (left);
<p align="justify">• WS = 1; channel 2 (right).
<p align="justify"> WS may change either on a trailing or leading edge of the serial clock, but it doesn’t need to be symmetrical. In the target, this signal is latched on the leading edge of the clock signal. The WS line changes one clock period before the MSB is transmitted. This allows the target transmitter to derive synchronous timing of the serial data that will be set up for transmission.

### SD
<p align="justify">The Serial Data or SD is the last wire where the payload is transmitted within 2 complements. So, it is very significant that the MSB is first transferred, because both the transmitter & receiver may include different word lengths. Thus, the transmitter or the receiver has to recognize how many bits are transmitted.

<p align="justify">• If the word length of the receiver is greater than the transmitter, then the word is shortened (LSB bits are set to zero).
<p align="justify">• If the word length of the receiver is less than the word length of the transmitter, then the LSB bits are ignored.

<p align="justify">And so, the MSB has a fixed position, whereas the position of the LSB depends on the word length. The transmitter always sends the MSB of the next word one clock period after the WS changes. Serial data sent by the transmitter may be synchronized with either the trailing (HIGH-toLOW) or the leading (LOW-to-HIGH) edge of the clock signal. However, the serial data must be latched into the receiver on the leading edge of the serial clock signal, and so there are some restrictions when transmitting data that is synchronized with the leading edge.

# I2C VS I2S

After analyzing how the I2S protocol works, let's take a look at some of the differences between I2C and I2S, which seem similar but actually have very different specifications.


<br />
<br />
<p align="center">
<img width="714x827"  src="https://user-images.githubusercontent.com/116280871/213448388-35d440eb-e7bc-451d-ac1e-dfa5cdc6737c.png">
<br />
<br />

# ADVANTAGES AND DISADVANTAGES OF I2S
## ADVANTAGES

The advantages of the I2S bus include the following:

<p align="justify">• I2S utilizes separate CLK & serial data lines. So it has very simple receiver designs as compared to asynchronous systems.
<p align="justify">• It is a single master device so there is no issue with data synchronization.
<p align="justify">•The microphone based on I2S o/p does not need an analog front end but is utilized within a wireless microphone by using a digital transmitter. By using this, you can have a totally digital connection between the transmitter & transducer.

## DISADVANTAGES

The disadvantages of the I2S bus include the following:

<p align="justify">• I2S is not proposed for transferring data through cables.
<p align="justify">• I2S is not supported within high-level applications.
<p align="justify">• This protocol has a synchronization problem between three signal lines which is noticed at high bit rate & sampling frequency. So this problem mainly occurs because of the variation of propagation delays among clock lines & data lines.
<p align="justify">• I2S does not include an error detection mechanism, so it can cause errors within data decoding.
<p align="justify">• It is mainly utilized for inter-IC communication on a similar PCB.
<p align="justify">• There are no typical connectors & interconnecting cables for I2S, so different designers use different connectors.