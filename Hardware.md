# Contents

1. <a href="#Background">Background</a>
1. <a href="#Arduino">Arduino Setup</a>
1. <a href="#RaspberryPi">Raspberry Pi Setup</a>
1. <a href="#Sensors">Sensors</a>

<a name='Background'/>
# Background

This hardware used in this project is:

- 1x Raspberry Pi 2 Model B+
- 2x Arduino Micro
- 3x nRF24L01+ 2.4Ghz Wireless Modules
- Min 1x MCP9701 TO-92 Temperature Sensor

The Raspberry Pi is used as a master node and is connected to one nRF24 module. The Arduino Micro's are the remote sensor nodes and each is connected to a nRF24 module and a temperature sensor.


<a name='Arduino'/>
# Arduino Setup

<a href="images/Arduino.png">[[images/Arduino.png]]</a>


<a name='RaspberryPi'/>
# Raspberry Pi

<a href="images/Raspberry.png">[[images/Raspberry.png]]</a>

1. Ensure that the SPI is enabled, and loads the kernel module on boot:   
    sudo raspi-config  
    
2. Do an upgrade and update of your Pi details can be found on the web


<a name='Sensors'/>
# Sensors

Sensors used are:
