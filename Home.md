Welcome to the ECE-387-MiddleTerm wiki!

Equipment – 
•	2x Arduino Mega
•	1x Arduino Uno
•	Jumper Wires
•	2x nRF24L01+ 2.4Ghz Wireless Transceiver
•	Breadboard
•	6x 220 ohms resistor
•	3x button switches
•	3x LED or 1 RGB LED
•	2x 10uF Capacitor
•       2x 100nF Capacitor
•	Power Module
•	Power adapter
•       Multi-meter


**Introduction** – 
	This project serves as a gateway to the multiple applications of wireless communication. I will be create designing a simple wireless remote. Three buttons will be set up on the transmitter node and three LEDs will be set up on the receiver node. Pushing a button on the transmitter node will corresponding to a LED on the receiver node. This a simple project to get familiar with wireless communication between two arudinos. This code is created using tmrh20's Getting Started code as reference. 

**Background** –

![](https://raw.githubusercontent.com/guow3/ECE-387-MiddleTerm/master/Pin%20Assignment.png)

                Figure 1: Pin Layout of the RF24 module [1]

The chip is design to operate at 3.3 V. The other 6 pins can tolerate 5V, 
thus these pin can be wired up directly to the Arduino. 
**For the Arduino MEGA the pins go into the following I/O**:
CE -> D7 (assignable)
CSN -> D8 (assignable)
SCK -> D52
MOSI -> D51
MISO -> D50
IRQ -> Unconnected
**Arduino UNO pin assignment:**
CE -> D7 (assignable)
CSN -> D8 (assignable)
SCK -> D13
MOSI -> D11
MISO -> D12
IRQ -> Unconnected

RF stands for radio frequency, which are electromagnetic wave with the frequency between 3kHz to 300 GHz. The nRF24L01+ module operates between 2.4GHz and 2.525Ghz. Wifi channels operate between 2.4GHz and 2.5Ghz. To avoid interference with wifi channel the RF should be set to operate in the upper 25 channels.

Bypass Capacitors/Transient Current - Every components that changes from one state to another have transient current. In ICs these sources are transistors. Due to parasitics and transient current, a voltage spike will occur in the power supply, which can caused system failure or a degrade in performances. Using a bypass capacitor allows voltage spikes to charge the capacitor and supply voltage when there a brief period of insufficient voltage. Based on Nordic's data sheet,it is recommend to use a 4.7uF capacitor in parallel to a smaller capacitor [4]. The larger capacitor is mainly for low frequency transient voltage and the smaller capacitor is for high frequency transient voltage. This is due to the parasitic impedance of the capacitors.      



**Procedure**
![](https://raw.githubusercontent.com/guow3/ECE-387-MiddleTerm/master/TransmitterDiagram.png)
Transmitter Schematics

![](https://raw.githubusercontent.com/guow3/ECE-387-MiddleTerm/master/ReceiverDiagram.png)
Receiver Schematics

The code for both of these design can be found in the code repository. Both of these code use the RF24 library, which can be downloaded with the Arduino IDE through library manager or from TMRh20 github page [2]. Once everything is wired up according to the schematics, the wireless control should be up and operating.

**Code Explanation**
The basic operation of the nRF24L01+ can be performed using the following functions:

RF24 (uint8_t _cepin, uint8_t _cspin) - Creates the module driver by setting the ce and csn pin in the argument.

begin (void) - Begin operation of the module

startListening(void) - Start listening oon the pipes opened for reading

stopListening(void) - Stop listening for messages and switches to transmit mode

available(void) - Checks for data that is available to be read

read (void *buf, uint8_t len) - Read the data on the reading pipe

write (const void *buf, uint8_t len) - Writes data to the writing pipe

openWritingPipe (const uint8_t *address) - Opens a pipe for writing.

openReadingPipe (uint8_t number, const uint8_t *address) - Opens a pipe for writing.

Additional details and other functions can be found in tmrh20's github page[2].

**Results**
![Top View](https://raw.githubusercontent.com/guow3/ECE-387-MiddleTerm/master/Top_View.jpg)
Top View

![](https://raw.githubusercontent.com/guow3/ECE-387-MiddleTerm/master/Receiver_View.jpg)
Receiver View

![](https://raw.githubusercontent.com/guow3/ECE-387-MiddleTerm/master/Transmitter_View.jpg)
Transmitter View

The code I created did not work. The transmitter arduino is registering my input, however the message (msg) is not being received by the receiver arduino. The methods I used to debug my hardware and software are list below:
* Double checking pin assignments
* Checking wire continuity with multi-meter
* Using Example code from tmrh20 library
* Adding bypass capacitors to filter out transient voltage/current
* Using a external power supply
* Communication between Mega and Uno instead of Mega and Mega
* Connecting the SCK, MOSI, and MISO to header pins instead of I/O pins
* Replacing modules

I briefly manage to get these modules to work with the help of my group member at his apartment. However, as soon I got back to my apartment, with the same setup, the modules fail to communicate.
    
**Conclusion**
For me, these modules were extremely hard to get working correctly. It seems like environmental or other factors are hindering the operation of this module. With more time and patience I would investigate the cause. However, this would be a huge time sink.   

**Resources**

[1]"Nrf24L01-2.4GHz-HowTo." Arduino-info -. N.p., n.d. Web. 24 Feb. 2016.
[https://arduino-info.wikispaces.com/Nrf24L01-2.4GHz-HowTo](https://arduino-info.wikispaces.com/Nrf24L01-2.4GHz-HowTo)

[2]"Design Goals." Optimized High Speed NRF24L01+ Driver Class Documenation: Optimized High Speed Driver for NRF24L01(+) 2.4GHz Wireless Transceiver. N.p., n.d. Web. 24 Feb. 2016.
[https://tmrh20.github.io/RF24/](https://tmrh20.github.io/RF24/)

[3]"Getting Started with NRF24L01+ on Arduino." Maniacbug. N.p., 03 Nov. 2011. Web. 24 Feb. 2016.
[https://maniacbug.wordpress.com/2011/11/02/getting-started-rf24/](https://maniacbug.wordpress.com/2011/11/02/getting-started-rf24/)

[4]"NRF24L01+." / 2.4GHz RF / Products / Home. N.p., n.d. Web. 24 Feb. 2016. 
[http://www.nordicsemi.com/eng/Products/2.4GHz-RF/nRF24L01P](http://www.nordicsemi.com/eng/Products/2.4GHz-RF/nRF24L01P)