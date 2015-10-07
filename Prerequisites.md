## Contents

1. <a href="#Background">Background</a>
1. <a href="#Downloading">Downloading and Installing</a>
	1. <a href="#Raspberry">Raspberry Pi</a>
	1. <a href="#Arduino">Arduino</a>

<a name='Background'/>
### Background

This project makes use of a number of other open source projects. A group of libraries know as *RF24* is used to provide the mesh network functionality for the nRF24 modules. Node.js and related plugins are used to provide a lightweight HTTP server. Curl is used by the master_node program to POST data to the lightweight HTTP server.

<a name='Downloading'/>
### Downloading and Installing

<a name='Raspberry'/>
#### Raspberry Pi

##### RF24 Libraries
The set of libraries needed are:
- RF24 Core
- RF24 Network
- RF24 Mesh
- RF24 Ethernet
- RF24 Gateway

Detailed information for each of these libraries along with getting started examples is available at: http://tmrh20.github.io/RF24/index.html

The developer of these libraries has provided a script to install and compile all the necessary libraries on the Raspberry Pi. 

The installer will prompt to install each of the libraries and build a RF24Gateway example, all the libraries are needed, the RF24Gateway example is not needed for this project however allow the script to build it as it can be used for troubleshooting.

On the Raspberry Pi:
````console
1. wget http://tmrh20.github.io/RF24Installer/RPi/install.sh  
2. chmod +x install.sh  
3. ./install.sh 
````
##### node.js
Steps for installing node.js on Raspbian are reproduced from:
https://learn.adafruit.com/node-embedded-development/installing-node-dot-js

The first step will be to add the apt.adafruit.com package repository to your Pi's /etc/apt/sources.list file. You can do this by running the following command.
````console	
curl -sLS https://apt.adafruit.com/add | sudo bash
````
	
Next, we will install the latest version of node.js using apt-get.
````console
sudo apt-get install node
````
	
If everything went as expected, we can check the installed version of node.js by running node -v.  At the time of this writing, the latest stable version of node.js was v0.12.0.
````console
	pi@raspberrypi ~ $ node -v
	v0.12.6
````

##### Curl
The curl development library can be installed using the APT package tool.
````console
	apt-get install libcurl4-openssl-dev
````

<a name='Arduino'/>
#### Arduino	
The libraries needed for the arduino are the RF24 libraries.

They need to be downloaded, unzipped and placed into the Arduino IDE libraries folder. 

Refer to the instructions from Arduino for manual installing libraries available here: https://www.arduino.cc/en/Guide/Libraries#toc5

You should rename the unzipped folder to remove the *-master* from the name.

- [RF24 Core](https://github.com/TMRh20/RF24/archive/master.zip)
- [RF24 Network](https://github.com/TMRh20/RF24Network/archive/master.zip)
- [RF24 Mesh](https://github.com/TMRh20/RF24Mesh/archive/master.zip)
- [RF24 Ethernet](https://github.com/TMRh20/RF24Ethernet/archive/master.zip)

