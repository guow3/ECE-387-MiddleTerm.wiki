Using the following setup I finally manage to get the transceivers to operate:
* Arduino Mega as Transmitter - SCK, MOSI, MISO connected to headers. Pin 9-> CE Pin 10 -> CSN. On board 3.3V power supply with a 10uF capacitor in parallel.
* Arduino Uno as Receiver - SCK, MOSI, MISO connected to headers. Pin 9-> CE Pin 10 -> CSN. On board 3.3V power supply 
* A sufficient distance between the transceivers. I did not measure the distance I used, but you can see it on the demo. 
* Uploading the code using two different computers (Previously I used the same computer)

![](https://raw.githubusercontent.com/guow3/ECE-387-MiddleTerm/master/Transmitter_v2.jpg)

![](https://raw.githubusercontent.com/guow3/ECE-387-MiddleTerm/master/Receiver_v2.jpg)

I used a different code that I derived from tmrh20 library's example code, Getting Started. I implemented my LED wireless controller into tmrh20's example code.   
Here is a video [Demo](https://drive.google.com/a/miamioh.edu/file/d/0B-qc2k3ZEcPuOWFSalFmT25KZkk/view?usp=sharing).