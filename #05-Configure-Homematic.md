# Step 1

Add the Gas Metering Homematic device to your Homematic network (howto see e.g. [here](https://asksinpp.de/Grundlagen/03_ccu.html))

# Step 2
Check the gas consumption per count event on your gas meter.
In the example below it is 

_1 imp = 0.01 m3_

This means every impuls equals a gas consumption of 0.01 m3.

![Gas Meter](https://github.com/JurgenO/GasMetering/blob/main/p147_GasMetering102.gif)


# Step 3
Configure the Gas Metering Homematic Device in the Homematic CCU.
* Sensor Type: Select "Gas"
* Gas Zählerkonstante: enter the gas consumption as printed on your gas meter (0.01 m3/ Imp in my case)


![Gas Meter](https://github.com/JurgenO/GasMetering/blob/main/HomematicConfig.gif)

