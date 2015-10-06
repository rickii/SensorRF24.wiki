## Contents

1. <a href="#Background">Background</a>
1. <a href="#Downloading">Downloading and Installing</a>
	1. <a href="#Raspberry">Raspberry Pi</a>
	1. <a href="#Arduino">Arduino</a>

<a name='Background'/>
### Background

This is the background info about the libraries needed.

<a name='Downloading'/>
### Downloading and Installing

<a name='Raspberry'/>
#### Raspberry Pi
For Arduino devices, the RF24, RF24Network and RF24Ethernet libraries need to be installed ( see http://tmrh20.github.io )
    Open the included Getting_Started_SimpleServer or Getting_Started_SimpleClient example
    Configure your chosen CE and CS pins for the radio connection.
    Configure the RF24Mesh nodeID (Any unique value from 3 to 255)
    Configure the IP address according to your preferences, (last octet must==nodeID) with the gateway set to the chosen IP of the RPi.
    Connect into your nodes web-server at http://ip-of-your-node:1000 from the RPi or configure the client sketch to connect to a server running on the Raspberry Pi. Note: To minimize memory usage on Arduino, edit RF24Network_config.h with a text editor, and uncomment #define DISABLE_USER_PAYLOADS. This will disable standard RF24Network messages, and only allow external data, such as TCP/IP information.

	
<a name='Arduino'/>
#### Arduino	
On the Raspberry Pi, a companion program, RF24Gateway must be installed along with the RF24 and RF24Network libraries

    wget http://tmrh20.github.io/RF24Installer/RPi/install.sh  
    chmod +x install.sh  
    ./install.sh  
    cd RF24Gateway/examples/ncurses 
    make 
    sudo ./RF24Gateway_ncurses 
    The application will require the user to specify an IP address and Subnet Mask: 10.10.2.2 and 255.255.255.0 are the defaults with RF24Ethernet examples
    Raspberry Pi defaults to the master node (00) using RF24Mesh. Secondary Raspberry pi nodes need to specify their RF24Network address or RF24Mesh nodeID.

	
Node js
https://learn.adafruit.com/node-embedded-development/installing-node-dot-js

