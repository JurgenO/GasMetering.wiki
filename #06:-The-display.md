# The content of the OLED display

The measurement cycle is 3 minutes. The display presents the measurements after every cycle.


## E: GAS_ENERGY_COUNTER
This corresponds to the Homematic GAS_**E**NERGY_COUNTER.
It shows the accumulated gas volume over time in m3. It starts at zero when the device resets.

## P: GAS_POWER
This corresponds to the Homematic GAS_**P**OWER parameter. 

**Note that it has been changed to display the gas consumption converted to m3/h !**


## I: Impulse
Number of **i**mpules received by the reed switch in the last 3 minutes.

## C: Configuration
This displays the Gas Metering Homematic device **c**onfiguration as received from Homematic CCU.

_Note 1: after reset 0.0 m3/ impulse is displayed_

_Note 2: If not "Gas" has been selected as "Sensor Type" in the Homematic CCU configuration a "Config Error" will be displayed._



![Display](https://github.com/JurgenO/GasMetering/blob/main/IMG-0750_c-web.jpg)
