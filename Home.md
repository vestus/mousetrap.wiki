_This project is still in the planning stages.._

Premise: A mousetrap that will alert the owner upon triggering (to avoid smelly messes).

Parts: Arduino D1 Mini wired in series with a microswitch and battery pack. Standard mousetrap is held by screws but removable for disposal.
When the trap activates, the switch connects power and the Arduino connects to the configured wifi, then enters deep sleep after 5 minutes.

Proto1
![20220828_142612](https://user-images.githubusercontent.com/6173152/189529624-b1105c60-f0fd-4705-b421-20dd45d29d55.jpg)
Pre-assembly
![20220828_130937](https://user-images.githubusercontent.com/6173152/189530040-e931b861-3105-4290-8fa3-cce5fb777e1e.jpg)

This worked well as a prototype only because my router has options to flag clients on connection. 

Rev2 goals: Use WifiManager and email packages to allow dynamic ssid config and email owner upon trigger.
Basic states:
  Power on -> Config page  < optional test cycle > -> wifi client and email send -> deep sleep
