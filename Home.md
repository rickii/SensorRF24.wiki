# Welcome to the SensorRF24 wiki!

##Home   
##Introduction
##What is the project


Getting started

               Hardware – connections, what is needed, diagrams

               RF24 libraries- install on arduino ide and on pi

               Developed software- installing, configuring

Demonstration

               The end to end product- screenshots of thingspeak etc.

Troubleshooting

Further information

               Ideas for sleeping nodes

               Battery life?

[Wiki Home](https://github.com/rickii/SensorRF24/wiki)

[connecting the sensor network to the internet web server.](https://github.com/rickii/SensorRF24/wiki/Connecting-the-sensor-network-to-the-internet-web-server)

[Troubleshooting, Problems and possible improvements](https://github.com/rickii/SensorRF24/wiki/Troubleshooting,-Problems-and-possible-improvements)

# What is the project


The aim of this project is to assess the possibilities and the performance of the nRF24 in terms of sending and receiving data from a range of sensors over a mesh network that maybe useful in an agricultural setting. 

The nRF24 network allows the sensor data to be sent to a base for analysis, in this case, the sensor data is sent to a web page on the thinkspeak web site for display. See the links on the main project page.



# Introduction

This wiki describes the various setups in the use of the nRF24 module for both the Arduino and The Raspberry Pi.This project is based on the library's and examples at tmrh20. see http://tmrh20.github.io

The audience for this wiki is aimed at the intermediate to advance designer as there is quite a bit of assumed knowledge of hardware, networks and web design. It doesn't provide intricate descritptions of the setups but aims to have enough information to successfully replicate this system.

This documentation is specific to these projects at this repository and is complimentary to the documentation found on the tmrh20 site. Some of the documentation on the tmrh20 site appears here and is presented as a convenience for the reader. 

The project is created exclusively for the use of sensors connected to a RF24 network so that the data is transmitted back to a base which is then processed.

The sensors presented here are analogue in nature which allows a generic approach. Serial type sensors is possible however each of these sensors require a specific approach to the code and is beyond the scope of this project. This approach also helps to isolate the methods so as to focus on the target goal of the system.

# overview of the system.

As mentioned, he system is specific in nature apart from the analogue sensors although the connections described are the same.

The RPi is used as a "base station" for the arduino micros which processes the sensor data. The sensor data is produced by the Arduino for the selected sensor. The RPi and the Arduino are networked wirelessly together via the nRF24 radio module. The networking software used is described in the following descriptions but is basically an ethernet TCIP connection that requires OSI layers which is made up from the libraries described below.

The RPi also connects to the internet to transport the data to a web server which it can then be displayed from anywhere using your web browser.
To achieve the connections, the RPi runs the gateway software and a node script which retives data and then posts it to the web.   

![System Overview](https://github.com/rickii/SensorRF24/blob/master/Overview.png)

# Getting Started

The system requires both hardware and software which are configured to allows a gateway to the internet for sensor data.

## hardware

The list of hardware are required as a minimum 

1. Rasberry PI (wheezy/linux operating system)

2. Arduino - UNO Micro or similar

3. nRF24 modules 2x as a minimum

4. sensor. In this case a generic analogue temperature sensor.

See the System overview diagram of how the hardware is assembled.

## sofware

The sofware was developed based on the tmrh20 nRF24 libraries and examples. The examples were modified to suit our particular needs which can be accessed on the main project page. In addition to the tmrh20 software http transmission was accomplished 

## Library’s used
The library's used are based on the tmrh20 libraries from https://github.com/TMRh20/RF24 and http://tmrh20.github.io/RF24/index.html
For general documentation http://tmrh20.github.io  
###  RF24
Base library for the nRF24
###  RF24Network: 
OSI Network Layer for multi-device communication. Create a home sensor network.
###  RF24Mesh: 
Dynamic Mesh Layer for RF24Network. Allows redunancy.
###  RF24Ethernet: 
TCP/IP Radio Mesh Networking (shares Arduino Ethernet API)

    All TMRh20 Documentation Main Page at http://tmrh20.github.io/RF24/index.html


# The Raspberry Pi

![](https://github.com/rickii/SensorRF24/blob/master/PI_nRF24_bb.jpg)

1. Ensure that the SPI is enabled, and loads the kernel module on boot:   
    sudo raspi-config  
    
2. Do an upgrade and update of your Pi details can be found on the web

## setup basic Library
     
A. Make a directory to contain the RF24 and possibly RF24Network lib and enter it:  

    mkdir ~/rf24libs  
    cd ~/rf24libs  

B.  Clone the RF24 Repo  

    git clone https://github.com/tmrh20/RF24.git RF24  

C.  Change to the new RF24 directory  

    cd RF24  

D. Build the library, and run an example file to test your setup and wiring:  

    sudo make install
    cd examples_RPi  
    make
    sudo ./gettingstarted
    

E. Test your setup
      
## note some gotchas 
Check the radio pins in the source code and general connections
    RPi - radio(22,0)
    Arduino  - radio(7,8) or radio(9,10)
    
    
Check that the RPI is set to master address 0 and the adruino is set to >0 (they must be unique)


If using an external power supply, ensure that any noise is filtered and if having problems with the communcation of the devices, try tying a ground pin between the nRF24 and the RPi together.

## After testing
##  RF24Mesh: 
Dynamic Mesh Layer for RF24Network




## RPi - RF24Network   

A. Enter the same directory that contains the RF24 library folder  

    cd ~/rf24libs  

B. Clone the RF24Network Repo  

    git clone https://github.com/tmrh20/RF24Network.git ntemp  

C. Copy the RF24Network folder to the current directory, and delete the rest  

    mv ntemp/RPi/RF24Network ./  
    rm -r ntemp  
    cd RF24Network  

D. Build the library  

    sudo make install
    cd examples  
    make  
    sudo ./helloworld_rx   OR   sudo ./helloworld_tx  
    

#RF24Ethernet

RF24Ethernet requires the RF24 and RF24Network_DEV libraries (optionally RF24Mesh)
See http://tmrh20.github.io for documentation and downloads

##RPi

On the Raspberry Pi, a companion program, RF24Gateway must be installed along with the RF24 and RF24Network libraries

    wget http://tmrh20.github.io/RF24Installer/RPi/install.sh  
    chmod +x install.sh  
    ./install.sh  
    cd RF24Gateway/examples/ncurses 
    make 
    sudo ./RF24Gateway_ncurses 
    The application will require the user to specify an IP address and Subnet Mask: 10.10.2.2 and 255.255.255.0 are the defaults with RF24Ethernet examples
    Raspberry Pi defaults to the master node (00) using RF24Mesh. Secondary Raspberry pi nodes need to specify their RF24Network address or RF24Mesh nodeID.

##Arduino

![](https://github.com/rickii/SensorRF24/blob/master/TempSensor1_bb.jpg)

    For Arduino devices, the RF24, RF24Network and RF24Ethernet libraries need to be installed ( see http://tmrh20.github.io )
    Open the included Getting_Started_SimpleServer or Getting_Started_SimpleClient example
    Configure your chosen CE and CS pins for the radio connection.
    Configure the RF24Mesh nodeID (Any unique value from 3 to 255)
    Configure the IP address according to your preferences, (last octet must==nodeID) with the gateway set to the chosen IP of the RPi.
    Connect into your nodes web-server at http://ip-of-your-node:1000 from the RPi or configure the client sketch to connect to a server running on the Raspberry Pi. Note: To minimize memory usage on Arduino, edit RF24Network_config.h with a text editor, and uncomment #define DISABLE_USER_PAYLOADS. This will disable standard RF24Network messages, and only allow external data, such as TCP/IP information.

Non-Raspberry Pi (Linux etc) Devices
Arduino can also function as a gateway for any Linux machine or PC/MAC that supports SLIP.
See the SLIP_Gateway and SLIP_InteractiveServer examples for usage without the need for a Raspberry Pi.

Accessing External Systems: Forwarding and Routing

In order to give your network or nodes access to your network or the internet beyond the RPi, it needs to be configured to route traffic between the networks.

    Run
    sudo sysctl -w net.ipv4.ip_forward=1 
    to allow the RPi to forward requests between the network interfaces
    sudo iptables -t nat -A POSTROUTING -j MASQUERADE 
    to allow the RPi to perform NAT between the network interfaces

Note
    This configuration is generally for initial testing only. Users may also need to add a static route to their local machine, or configure port forwarding on the RPi.
    See the following links for more information on configuring and using IPTables:
    http://www.karlrupp.net/en/computer/nat_tutorial
    http://serverfault.com/questions/326493/basic-iptables-nat-port-forwarding

Warning
    Note: Users are responsible to manage further routing rules along with their IP traffic in order to prevent unauthorized access.

Advanced (uIP) Configuration and Info

See the User Configuration section for modifying uip-conf.h

  



# The Arduino




# Software 


# Optimized Raspberry Pi RF24 and RF24 Network Libraries  

 General Documentation: http://tmrh20.github.io  
   
 Library functions are mostly the same.  
 See the included examples for RPi specific usage  
 

# Connection Info

Using pin 15/GPIO 22 for CE, pin 24/GPIO8 (CE0) for CSN

Can use either RPi CE0 or CE1 pins for radio CSN.
Choose any RPi output pin for radio CE pin.

**Constructor:**

    RF24 radio(RPI_V2_GPIO_P1_15,BCM2835_SPI_CS0, BCM2835_SPI_SPEED_8MHZ);
    or
    RF24 radio(RPI_V2_GPIO_P1_15,BCM2835_SPI_CS1, BCM2835_SPI_SPEED_8MHZ);

**Pins:**  

| PIN | NRF24L01 |    RPI     | RPi -P1 Connector |
|-----|----------|------------|-------------------|
|  1  |   GND    | rpi-gnd    |     (25)          |
|  2  |   VCC    | rpi-3v3    |     (17)          |
|  3  |   CE     | rpi-gpio22 |     (15)          |
|  4  |   CSN    | rpi-gpio8  |     (24)          |
|  5  |   SCK    | rpi-sckl   |     (23)          |
|  6  |   MOSI   | rpi-mosi   |     (19)          |
|  7  |   MISO   | rpi-miso   |     (21)          |
|  8  |   IRQ    |    -       |       -           |
  
  
See http://www.airspayce.com/mikem/bcm2835/index.html for BCM2835 class documentation.  
Note: The BCM library has been customized slightly to allow use of hardware CE pins not
in use for SPI, and to include a millis() function.  
   
****************
  
Based on the arduino lib from J. Coliz <maniacbug@ymail.com>.  
the library was berryfied by Purinda Gunasekara <purinda@gmail.com>.  
then forked from github stanleyseow/RF24 to https://github.com/jscrane/RF24-rpi  
Network lib also based on https://github.com/farconada/RF24Network

Currently optimized and aligned with Arduino fork of libraries by TMRh20:  
https://github.com/tmrh20/RF24/RPi and https://github.com/tmrh20/RF24Network/RPi  
Documentation: http://tmrh20.github.io
