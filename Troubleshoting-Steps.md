#Troubleshooting steps.
1. make sure you wiring is in sync with your software. There is no standard pin assignments to radio(X,X), just common ones.
2. Make sure your node assignment is unique. 0 for master and 1,2,3 etc.
3. Use of external power can sometimes be a source of communication problem. If your devices use less than 100mA, then use the on board power. If you must use external power, then try tying the ground of the external power supply to the boards ground pin. You can also make use of a capacitor for filtering.
4. Try to keep the nRF24 in line of sight and within range whilst testing. You may effectively be working in a Faraday cage (like my steel shed).

#Problems
Problems with the arduino and the RPi are mostly with power which can restrict the number of external devices attached. 

## note some gotchas 
Check the radio pins in the source code and general connections
    RPi - radio(22,0)
    Arduino  - radio(7,8) or radio(9,10)