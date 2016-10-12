# Adventures in low power! 

Links:
<http://www.home-automation-community.com/arduino-low-power-how-to-run-atmega328p-for-a-year-on-coin-cell-battery/>

# Low power on the MySensorNode

To power the node from batteries, here are some tips:

*You WILL fry the wireless chip if you feed it with more than 3.3v! Always feed the arduino and wireless NRF24L01+ chip with 3.3v unless you use the USB connector. 

#How to use an external power supply to power the node (such as batteries or a Lab Power Supply)
1. Remove the jumper that says Nano3v3 to NRF. This way the wireless chip doesn't get its juice from the USB-serial chip any more; since that thing doesn't work anyway if you don't use the USB connector.
2. At the bottom, next to BT1, there is a "-" and "+" sign. Using some wires, connect these to a power supply (batteries or anything else), taking care not to exceed 3.3v as the input voltage! 
3. Connect these two pins, to enable the power input:

![batterypower](https://github.com/marcovannoord/MysensorNode/blob/master/how-to-use-battery-power.jpg)
4. Now your node should work! Remember to remove the connection between the two pins you just made, and re-connect Nano3v3ToNRF if you want to use the USB-connection again. If you forget to remove the jumper from step 3, the wireless chip will be fried. 
