## Contents

1. <a href="#Background">Background</a>
1. <a href="#Arduino">Arduino</a>
1. <a href="#RaspberryPi">Raspberry Pi</a>
1. <a href="#Sensors">Sensors</a>

<a name='Background'/>
## Background

This is the background info about the hardware used.

The list of hardware are required as a minimum 

1. Rasberry PI (wheezy/linux operating system)

2. Arduino - UNO Micro or similar

3. nRF24 modules 2x as a minimum

4. sensor. In this case a generic analogue temperature sensor.

See the System overview diagram of how the hardware is assembled.

<a name='Arduino'/>
## Arduino

<a href="images/TempSensor1_bb.jpg">[[images/TempSensor1_bb.jpg]]</a>


<a name='RaspberryPi'/>
## Raspberry Pi

<a href="images/PI_nRF24_bb.jpg">[[images/PI_nRF24_bb.jpg]]</a>

1. Ensure that the SPI is enabled, and loads the kernel module on boot:   
    sudo raspi-config  
    
2. Do an upgrade and update of your Pi details can be found on the web


<a name='Sensors'/>
## Sensors

Sensors used are:
