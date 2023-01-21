# Parametrization of CODEC WM8731
Parametrization is done using 2-wire serial control mode(I2C).
The WM8731/L supports a 2-wire MPU serial interface. The device operates as a slave device only.
The WM8731/L has one of two slave addresses that are selected by setting the state of pin 15,
(CSB).

![image](https://user-images.githubusercontent.com/91777560/213535431-c0109468-6a65-4949-a3ea-53b3fa90f349.png)


# POWER UP SEQUENCE
1. Set all required bits in the Power Down register (0Ch) to ‘0’; EXCEPT the **OUTPD**
bit, this should be set to ‘1’ (Default).
2. Set required values in all other registers except 12h (Active).
3. Set the ‘Active’ bit in register 12h.
4. The last write of the sequence should be setting **OUTPD** to ‘0’ (active) in register
0Ch, enabling the DAC signal path, free of any significant power-up noise. 

# LOOPBACK
For example we will setup codec for loop back. Audio data path is shown bellow.

![image](https://user-images.githubusercontent.com/91777560/213865264-03e2c15e-e10e-45e1-84d7-9de32c10660a.png)

In this example we need to enable **MIC BOOST**, also set amplification in **SIDETONE** register, field **SIDEATT**. In this field default value is **00**. We will keep that value, it means **-6dB**. After that we need to enable microphone path.

## SETTING UP ALL REQUIRED BITS
First we need to set all required bits in the Power Down register (0Ch) to ‘0’; EXCEPT the **OUTPD** bit, this should be set to ‘1’ (Default).
This value needs to be written to register: `000010000`

![image](https://user-images.githubusercontent.com/91777560/213534048-75058976-8d29-4559-b9bf-76b14fd1940d.png)

We need to set active register to low in order to properly setup our codec
In active register this value needs to be written `000000000`

![image](https://user-images.githubusercontent.com/91777560/213539976-546d32a0-529c-4621-8600-e4d82b71290e.png)

Next we set required values in all other registers.

In our first try we need to do loopback. That is done by setting analog data path in next register. Analog path must be from microphone to lineout.
This value needs to be written to register: `000100101`

![image](https://user-images.githubusercontent.com/91777560/213532585-13c03386-f41a-45bc-8e7b-82d03128adea.png)

Default value of this register is set to send linein analog to output. We changed so that source is microphone, by setting bits 5, 2 and 0 to 1 and all other to 0.


In this case we will use **24 bits** data format. Setting it is done by writing data in next register.

![image](https://user-images.githubusercontent.com/91777560/213536490-e8f9d8b6-814b-4816-bd9f-0709787c21a4.png)

Default value of this register is good for our case, and we won't change it.


Next is sampling rate 
We will use **12MHz** clock, and for that we need to set to `0` **CLKIDIV2** bit.
This value needs to be written to register: `000001010`

![image](https://user-images.githubusercontent.com/91777560/213542650-cab4f2a8-a59c-4ea8-a03c-b45927b88f68.png)

Set ACTIVE bit
In register `0001001` we need to set Active bit to one. This is sequence: `000000001`

Then power up
`00000000`


