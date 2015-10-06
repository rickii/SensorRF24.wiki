#Troubleshooting, Problems and possible improvements

#Troubleshooting steps.
1. make sure you wiring is in sync with your software. There is no standard pin assignments to radio(X,X), just common ones.
2. Make sure your node assignment is unique. 0 for master and 1,2,3 etc.
3. Use of external power can sometimes be a source of communication problem. If your devices use less than 100mA, then use the on board power. If you must use external power, then try tying the ground of the external power supply to the boards ground pin. You can also make use of a capacitor for filtering.
4. Try to keep the nRF24 in line of sight and within range whilst testing. You may effectively be working in a Faraday cage (like my steel shed).

#Problems
Problems with the arduino and the RPi are mostly with power which can restrict the number of external devices attached. 


#possible improvements
Whilst we were developing this project, our focus has been on getting the system operational. There are quite a number of improvements and optimizations that can be made.
If for instance battery life is a consideration, the use of interrupts would be highly beneficial. This project exclusively makes use of polling which is generally simple to implement although not very efficient in a number of ways. Interrupt driven software can make use of the sleep functions conserving power as an example the main loop can sleep whilst waiting for an interrupt which then runs the interrupt handler.
Another "self criticism" of our software is not making use of pointers for a more efficient use of memory which is especially the case with the smaller Arduinos. The use of better memory management techniques allows more devices to be connected and or more complexity to be built in.  
A better data error checking regime will better detect and correct problems with the data before transmission would be a helpful addition to the software  
The *Client_NetMesh_Ana_gps.ino* file in the git repositry is a clasic example of a failed effort due to the amount of memory used. It is included as an example for someone to optimize or use on a more powerful arduino.  

Software for the Raspberry Pi would benefit from a generic point of view from using Configuration files. 