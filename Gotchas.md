## note some gotchas 
Check the radio pins in the source code and general connections
    RPi - radio(22,0)
    Arduino  - radio(7,8) or radio(9,10)
    
    
Check that the RPI is set to master address 0 and the adruino is set to >0 (they must be unique)


If using an external power supply, ensure that any noise is filtered and if having problems with the communcation of the devices, try tying a ground pin between the nRF24 and the RPi together.
